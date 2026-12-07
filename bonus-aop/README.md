# Bonus AOP component — Method cache

> Implement a component for security or for analysis of SQL statements or for caching or for
> debugging or for wacky using AOP. (All names will be in English.) This part will be done in teams
> of maximum 2 people. In determining the score will take into account the complexity of
> implemented component.

- **Category:** caching.
- **Team:** `<name 1>`, `<name 2>` (maximum 2 people).
- **Code:** `disease-prediction-be`, package `com.diseaseprediction.cache`, branch
  `feat/caching-aspect` (based on the admin console branch, MDD Iteration 12c).
- **Status:** implemented and tested; 260 backend tests pass, the `cache` package has 98.3% line
  and 86.2% branch coverage.

The project already has an AOP security component, the Personal Data Access Guard (see
`mdd/iteration6/README.md`, Part B). This component is separate: it is about caching, and it is
built and tested on its own.

---

## 1. The problem it solves

Every API request goes through `RoleAuthoritiesConverter`, which loads the signed-in user from the
database to get the role and the account status. That is one query per request, for data that
changes rarely.

Caching it is not trivial, because the value is a **security decision**. When an administrator
deactivates an account (Iteration 12c), the very next request of that account must be refused, on
every backend instance. Production runs **two replicas** (`replicas: 2` in the GitOps deployment),
each with its own memory. A cache that only expires after a while would let a blocked user in for
that while.

## 2. What it provides

| Element | Kind | Role |
| --- | --- | --- |
| `@Cached(cache, key, unless)` | annotation | Cache the return value of a bean method. `key` and `unless` are SpEL over the arguments and `#result`. |
| `@EvictCache(cache, key, allEntries)` | repeatable annotation | Remove entries after the method returns. `key` may call beans, e.g. `@identityDirectory.identityIdOf(#userId)`. |
| `CachingAspect` | `@Around` aspect | Hit → return the stored value; miss → call the method, store the result unless `unless` is true. Exceptions are never cached; `null` is. |
| `CacheEvictionAspect` | `@AfterReturning` aspect | Works out the keys at once; evicts **after the surrounding transaction commits**, or at once when there is none. A failed method evicts nothing. |
| `CacheRegistry` | component | Caffeine caches with a time to live and a size limit from configuration, an **epoch** per cache, and counters. |
| `CacheKeyResolver` | component | Evaluates and keeps parsed SpEL; bean references are allowed. |
| `ClusterCacheInvalidation` | lifecycle component | Announces evictions to the other instances with PostgreSQL `LISTEN/NOTIFY`, and applies theirs. |
| `CacheStatistics`, `GET /api/admin/caches` | record, endpoint | Hits, misses, hit rate, size, local and remote evictions, resets, rejected stale puts. Admins only. |

It is used in one place today:

```java
@Cached(cache = "identities", key = "#identityId", unless = "#result.isEmpty()")
public Optional<IdentitySnapshot> find(String identityId)          // IdentityDirectory

@EvictCache(cache = "identities", key = "@identityDirectory.identityIdOf(#userId)")
public AdminUser deactivate(UUID userId, DeactivateUserRequest r)  // AccountAdminService (and reactivate)
```

`IdentitySnapshot` holds the user id, the role and the status only: no name, no email, no health
data, and no JPA entity.

## 3. Design decisions

| Decision | Chosen | Rejected, and why |
| --- | --- | --- |
| How to cache | Own annotations and aspects | Spring's `@Cacheable`: it would work, but nothing would be implemented, which the task asks for. |
| What to store | A small immutable record | The `User` entity: lazy collections fail outside the session, and it holds personal data. |
| When to evict | After the transaction commits | Before or during the method: a rollback would empty the cache for nothing, and another request could refill it with the old value before the commit. |
| Stale refill while loading | Epoch check on store (§4.3) | Ignoring it: a request that read the old row just before the commit would store it for the whole time to live. |
| Other replicas | PostgreSQL `LISTEN/NOTIFY` | Time to live only: a blocked user stays in on the other replica until expiry. Redis pub/sub: a new service to run and secure. |
| Empty results | Not cached (`unless`) | Caching "no profile yet": onboarding and accepted invitations would need their own evictions. |
| Missed notifications | Empty every cache after reconnecting | Trusting the cache: notifications sent while disconnected are lost. |

## 4. How it works

### 4.1 Structure (`cache_class.mmd`)

```mermaid
classDiagram
    namespace Annotations {
        class Cached {
            <<annotation>>
            +cache String
            +key String (SpEL)
            +unless String (SpEL)
        }
        class EvictCache {
            <<annotation, repeatable>>
            +cache String
            +key String (SpEL)
            +allEntries boolean
        }
    }
    namespace Aspects {
        class CachingAspect {
            <<aspect, @Around>>
            +cache(call, cached) Object
        }
        class CacheEvictionAspect {
            <<aspect, @AfterReturning>>
            +evict(call, result) void
            -schedule(cache, key) void
        }
    }
    namespace Core {
        class CacheRegistry {
            +lookup(cache, key) Optional
            +epoch(cache) long
            +putIfCurrent(cache, key, value, epoch) boolean
            +evict(cache, key, source) void
            +evictAll(cache, source) void
            +evictEverything(source) void
            +statistics() CacheStatistics[]
        }
        class CacheKeyResolver {
            +key(call, expression, result) String
            +isTrue(call, expression, result) boolean
        }
        class ClusterCacheInvalidation {
            <<SmartLifecycle>>
            +announce(cache, key) void
            -listen() void
            ~apply(payload) void
        }
        class CacheProperties {
            +caches Map~String, Spec~
            +clusterInvalidation boolean
        }
        class CacheStatistics {
            <<record>>
            +hits, misses, size
            +localEvictions, remoteEvictions
            +resets, stalePutsRejected
            +hitRate() double
        }
    }
    namespace Use {
        class IdentityDirectory {
            +find(identityId) Optional~IdentitySnapshot~
            +identityIdOf(userId) String
        }
        class IdentitySnapshot {
            <<record>>
            +userId UUID
            +role UserRole
            +status AccountStatus
        }
        class RoleAuthoritiesConverter
        class AccountAdminService {
            +deactivate(userId, request)
            +reactivate(userId)
        }
    }

    CachingAspect ..> Cached : enforces
    CacheEvictionAspect ..> EvictCache : enforces
    CachingAspect --> CacheRegistry
    CachingAspect --> CacheKeyResolver
    CacheEvictionAspect --> CacheRegistry
    CacheEvictionAspect --> CacheKeyResolver
    CacheEvictionAspect --> ClusterCacheInvalidation : announce
    ClusterCacheInvalidation --> CacheRegistry : evict (remote)
    CacheRegistry --> CacheProperties
    CacheRegistry ..> CacheStatistics
    IdentityDirectory ..> Cached : find()
    IdentityDirectory --> IdentitySnapshot
    AccountAdminService ..> EvictCache : deactivate(), reactivate()
    RoleAuthoritiesConverter --> IdentityDirectory : every API request
```

### 4.2 A cached request, a deactivation and the other replica (`cache_sequence.mmd`)

```mermaid
sequenceDiagram
    autonumber
    actor Patient
    actor Admin
    participant A as Backend replica A
    participant B as Backend replica B
    participant DB as PostgreSQL

    Note over Patient,B: Patient requests, answered by replica B
    Patient->>B: GET /api/assessments
    B->>B: CachingAspect: identities[sub]? miss
    B->>DB: find user by identity
    DB-->>B: role PATIENT, status ACTIVE
    B->>B: putIfCurrent (epoch unchanged) → stored
    Patient->>B: GET /api/assessments (again)
    B->>B: hit: no database query

    Note over Admin,DB: An admin deactivates the patient on replica A
    Admin->>A: POST /api/admin/users/{id}/deactivate
    A->>DB: BEGIN, update status, pg_notify(cache, sub)
    A->>DB: COMMIT
    DB-->>B: NOTIFY delivered only after the commit
    B->>B: evict identities[sub] (remote), epoch + 1
    A->>A: afterCommit: evict identities[sub] (local)

    Patient->>B: GET /api/assessments
    B->>B: miss
    B->>DB: find user by identity
    DB-->>B: status DEACTIVATED
    B-->>Patient: 403 account-deactivated

    Note over B,DB: If B's listening connection drops, B empties every cache before listening again
```

`pg_notify` runs inside the admin's transaction, so PostgreSQL delivers it only if that transaction
commits. Each instance skips its own notifications (they carry an instance id), because it evicts
locally after the commit.

### 4.3 The stale-fill race (`stale_fill_race.mmd`)

```mermaid
sequenceDiagram
    autonumber
    participant R as Request (cache miss)
    participant C as CacheRegistry
    participant DB as PostgreSQL
    participant E as Admin change + eviction

    R->>C: epoch("identities") = 7
    R->>DB: read user (status ACTIVE)
    E->>DB: commit status DEACTIVATED
    E->>C: evict(sub): epoch = 8
    R->>C: putIfCurrent(sub, ACTIVE, epoch 7)
    C-->>R: rejected (epoch is 8), counted as stalePutsRejected
    Note over R,C: Without the epoch, the old ACTIVE value would be cached for the whole TTL
```

Each cache has a counter, the epoch, that every eviction increases. A miss reads the epoch before
calling the method and stores the result only if the epoch has not changed. Check and store happen
under the same lock the evictions take.

### 4.4 Ordering

The caching aspects run after the access guard aspects and before Spring's transaction
interceptor (`CacheOrder`). So the access guard still audits every call, and an eviction on a
`@Transactional` method happens after that method's own transaction has committed.

## 5. Configuration

```properties
app.cache.caches.identities.ttl=${CACHE_IDENTITIES_TTL:30s}
app.cache.caches.identities.max-size=${CACHE_IDENTITIES_MAX_SIZE:10000}
app.cache.cluster-invalidation=${CACHE_CLUSTER_INVALIDATION:true}
```

A method that names an unconfigured cache fails with a clear error. The time to live bounds the
worst case if an eviction is ever missed. No GitOps or Vault change is needed: the notifications
use the existing database.

## 6. Tests and coverage

| Test class | Kind | What it shows |
| --- | --- | --- |
| `CacheRegistryTest` | unit | Store and expiry, the `null` marker, the epoch rejecting a stale value, evictions by source, counters, the size limit, invalid settings, unknown caches. |
| `CachingAspectsTest` | Spring proxies, no database | Hits and misses, keys from SpEL / all arguments / `#result` / beans, `unless`, `null` results, exceptions not cached, repeated `@EvictCache`, eviction only after commit, nothing on rollback or failure, announcements to other instances. |
| `CacheIntegrationTest` | full stack, PostgreSQL | Repeated requests are cache hits; a user without a profile is not cached; a deactivation is refused on the very next request; the notification is sent on commit and not for a refused change; a notification from "another replica" evicts here; after the listener's connection is killed it empties the caches and listens again; `GET /api/admin/caches` for admins only. |

Coverage of `com.diseaseprediction.cache` (JaCoCo, `./mvnw clean test`): **98.3% lines, 86.2%
branches**. The build has a JaCoCo `check` rule that fails below 80% for either. Open
`target/site/jacoco/com.diseaseprediction.cache/index.html` for the per-class numbers.

## 7. How to demo it

1. Run the backend and the frontend locally, sign in as the administrator.
2. Use the app for a few pages, then call `GET /api/admin/caches` with the admin's token (or open
   it from the browser's network tab): `hits` grows, `misses` stays small.
3. Deactivate a signed-in patient from **Users**: their next click shows "Your account is
   deactivated", and `localEvictions` went up by one.

## 8. Limits

- Each instance keeps its own cache and its own counters; `GET /api/admin/caches` answers for the
  instance that served it.
- The listener holds one database connection per instance permanently (out of Hikari's default
  pool of 10).
- Doctor verification is not in the snapshot, so it needs no eviction; if a cached value ever
  includes it, `verifyDoctor` must get an `@EvictCache` too.
- Only one cache uses the component today. Others can be added by configuration and annotations.

---

## Use of AI tools

- **Tool:** Kiro IDE (agent mode).
- **Model:** Claude Opus 5.5.
- **Date:** 2026-12-07.

The prompts below are the session that produced this component, in order, with the assistant's
answers summarised. Prompts are quoted as typed.

1. > Implement a component for security or for analysis of SQL statements or for caching or for
   > debugging or for wacky using AOP. (All names will be in English) This part will be done in
   > teams of maximum 2 people. In determining the score will take into account the complexity of
   > implemented component. //do we have this?

   The assistant identified the Personal Data Access Guard (Lab 9) as the existing AOP security
   component and listed its annotations, aspects and tests.
2. > this part that we are talking about, can be more classified in: [the same task text]

   The assistant explained that the admin console (Iteration 12c) is security work but not an AOP
   component: it uses the access guard's audit aspect, while its own checks are a security filter
   and services. It suggested two new AOP components, SQL statement analysis or caching.
3. > so can we do chaching?

   The assistant proposed this design: own annotations and aspects instead of Spring's
   `@Cacheable`, a cache of the identity lookup made on every request, eviction after commit,
   statistics, and a time to live as the bound for other replicas.
4. > lets do on another branch, doncumented on docs as bonus -aop and document the use of ai

   The assistant implemented the component on `feat/caching-aspect`, wrote the tests and this
   page. Changes from the proposal and problems met:
   - It found in the GitOps repo that production runs two backend replicas, so a time to live
     alone was not enough. It added `ClusterCacheInvalidation` with PostgreSQL `LISTEN/NOTIFY`
     instead of the accepted delay of the proposal.
   - It added the epoch check after reasoning about a request that reads the old row while an
     eviction commits (§4.3).
   - One existing test failed once the cache was on: two test helpers change the account status
     directly in the database, bypassing the admin service. They now evict the cache themselves.
   - The first aspect test failed twice: the configuration properties were registered twice, and
     the test read a field through a Spring proxy. Both were fixed in the test.
   - It added the reconnect test after seeing the listener's recovery code uncovered, and a JaCoCo
     rule so the package stays above 80%.

**How the output was used.** The code, tests, diagrams and this page were generated by the
assistant in that session and reviewed by the team.

[Team: record your own review and any changes you make after this session here.]
