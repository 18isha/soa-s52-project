# Changes: Subscribe & Pay feature and rubric fixes

## New feature: Subscribe & Pay
`POST /gateway/subscriptions/subscribe` with body `{"userId": 1000, "planId": 1}`
1. SubscriptionService calls **UserService** through Eureka and checks the user exists (404 if not).
2. It reads the plan price from the `subscription_plans` table.
3. It calls **MockPaymentService** `/payments/process` through Eureka.
4. If the payment is SUCCESS, the subscription is **ACTIVE** with startDate and endDate. If not, it's **PAYMENT_FAILED**. `@Transactional`.
5. If UserService or PaymentService is down, you get a **503** with a clear message.

Also: renew (`PUT /subscriptions/{id}/renew`), cancel (`DELETE /subscriptions/{id}`), user history, by status, and expiring soon.

---

## File-by-file changes

### Gateway
| File | Change |
|---|---|
| `controller/GatewayController.java` | **Rewritten.** One route for every service and every method (GET/POST/PUT/DELETE). It used to be GET only. |
| `service/GatewayService.java` | **Rewritten.** Forwards through Eureka (`@LoadBalanced`), passes back the service's own status code, returns 503 if a service is down, and sends X-User/X-Role headers. |
| `security/SecurityConfig.java` | **Rewritten.** JWT filter added, stateless session, **role-based rules** (ADMIN/USER), **CORS**, and JSON 401/403. |
| `security/JwtFilter.java` | **Rewritten.** Removed `@Component` (it was blocking login). Skips `/gateway/auth/**` and OPTIONS. Reads the **role** from the token and sets `ROLE_ADMIN`/`ROLE_USER`. |
| `security/SecurityResponses.java` | **New.** JSON error writer. |
| `service/JwtService.java` | Secret is read from properties, not hardcoded. Returns claims. |
| `application.properties` | Added `jwt.secret` (same as UserService). |

### UserService
| File | Change |
|---|---|
| `model/User.java` | Added `password` (BCrypt, never returned in JSON). Fixed the constructor `role` bug. Id auto-generated (sequence from 1000). `@NotBlank`/`@Email` validation, unique username and email. |
| `controller/AuthController.java` | **Rewritten.** `POST /auth/register` (new). `/auth/login` checks the DB with BCrypt, not hardcoded. The token carries role and userId. |
| `controller/UserController.java` | `ResponseEntity` + status codes (201/200/404), `@Valid`, new `GET /users/role/{role}`. |
| `service/UserService.java` | Throws 404 instead of returning null. `updateUser` now updates role and password. Duplicate checks. `@Transactional`. |
| `service/JwtService.java` | Secret and expiry from properties. Token includes `role` and `userId`. |
| `repo/UserRepo.java` | Query methods: `findByUsername`, `existsByUsername`, `existsByEmail`, `findByRole`. |
| `config/AppConfig.java` | **New.** BCrypt encoder, plus a default admin created at start: **admin / admin123**. |
| `dto/` `exception/` | **New.** `RegisterRequest`, `LoginRequest`, `ApiResponse`, `GlobalExceptionHandler`. |
| `pom.xml` | Added `spring-boot-starter-validation` and `spring-security-crypto`. |

### SubscriptionService
| File | Change |
|---|---|
| `model/SubscriptionPlan.java` | **Was empty, now an `@Entity`** (name, price, durationDays, description) with validation. |
| `model/Subscription.java` | `planId` replaced by a **`@ManyToOne` relationship to SubscriptionPlan**. Added `paymentTxnId`. |
| `repo/PlanRepo.java` | **Was empty, now a JpaRepository** with `existsByNameIgnoreCase`, `findByPriceLessThanEqual`. |
| `repo/SubscriptionRepo.java` | `findByUserId`, `findByStatus`, `existsBy...`, and a custom `@Query` for expiring ones. |
| `service/SubscriptionService.java` | **Rewritten:** the Subscribe & Pay flow, renew, cancel, and service-to-service calls with error handling. `@Transactional`. |
| `service/PlanService.java` | **New.** Plan CRUD. |
| `controller/SubscriptionController.java` | **Rewritten:** subscribe, list, by id, by user, by status, expiring, renew (PUT), cancel (DELETE). |
| `controller/PlanController.java` | **New.** Full CRUD `/plans` (GET/POST/PUT/DELETE). |
| `config/RestConfig.java` | **New.** `@LoadBalanced RestTemplate`. |
| `dto/` `exception/` | **New.** `SubscribeRequest`, `ApiResponse`, `GlobalExceptionHandler` (400/404/503/500). |
| `pom.xml` | Added `spring-boot-starter-validation`. |

### MockPaymentService
| File | Change |
|---|---|
| `controller/PaymentController.java` | `ResponseEntity` + 201/404, new `GET /payments/subscription/{subId}`. |
| `repo/PaymentRepo.java` | `findBySubId` query method. |
| `service/PaymentService.java` | `@Transactional` and `getBySubscription`. |

### eurekaServer
No change.

---

## How to run and demo (Postman)
Start in this order: **eurekaServer, then UserService, SubscriptionService, MockPaymentService, then Gateway**. Check http://localhost:9000 to see all 4 services registered.

> If an old table gives an error at startup, drop the `subscriptions` and `users` tables once (ddl-auto=update recreates them).

All calls go to **http://localhost:8000**.

1. **Login as admin:** `POST /gateway/auth/login` with `{"username":"admin","password":"admin123"}`. Copy the token.
2. **Create a plan (ADMIN):** `POST /gateway/plans`, header `Authorization: Bearer <token>`, body `{"name":"Gold","price":499,"durationDays":30,"description":"Monthly gold"}`. Returns **201**.
3. **Register a user:** `POST /gateway/auth/register` with `{"username":"isha","email":"isha@gmail.com","password":"isha123"}`. Note the `userId`.
4. **Login as the user** and copy the user token.
5. **Subscribe & Pay (USER):** `POST /gateway/subscriptions/subscribe` with `{"userId":1001,"planId":1}`. Status **ACTIVE**.
6. **Show role security:** with the USER token, `POST /gateway/plans` returns **403**. With no token it returns **401**.
7. **Show validation:** register with a bad email returns **400** with field errors.
8. **Show error handling:** stop MockPaymentService and subscribe again. You get **503**, "MockPaymentService is not available".
9. `PUT /gateway/subscriptions/{id}/renew`, `DELETE /gateway/subscriptions/{id}`, `GET /gateway/subscriptions/user/{userId}`, and `GET /gateway/payments/subscription/{subId}`.

## Role rules
| Endpoint | Who |
|---|---|
| `/gateway/auth/**` | Everyone |
| POST/PUT/DELETE `/gateway/plans` | ADMIN |
| GET all users, DELETE user, GET all payments, GET all subscriptions, by status, expiring | ADMIN |
| Subscribe, renew, cancel, view plans, own history | USER or ADMIN |
