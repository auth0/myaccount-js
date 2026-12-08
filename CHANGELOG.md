# Change Log

## [v1.0.0-beta.5](https://github.com/auth0/myaccount-js/tree/v1.0.0-beta.5) (2026-12-08)

[Full Changelog](https://github.com/auth0/myaccount-js/compare/v1.0.0-beta.4...v1.0.0-beta.5)

### Features

- New `organizations` client on `MyAccountClient` with `list()` and `create()`. `list()` returns a paginated list of the organizations the authenticated user belongs to and supports `from` and `take`. `create()` creates an organization from the tenant's default organization template and adds the authenticated user as its first member, with optional `display_name` and `branding`, along with the related `Organization`, `OrganizationBranding` and `OrganizationBrandingColors` types [#32](https://github.com/auth0/myaccount-js/pull/32)

## [v1.0.0-beta.4](https://github.com/auth0/myaccount-js/tree/v1.0.0-beta.4) (2026-11-18)

[Full Changelog](https://github.com/auth0/myaccount-js/compare/v1.0.0-beta.3...v1.0.0-beta.4)

### Features

- New `profile` client on `MyAccountClient` with `get()` and `patch()` for reading and updating the authenticated user's profile attributes. `get()` accepts `fields` and `include_fields` to select which attributes are returned and includes a per-field `profile_policy` showing which fields are writable. `patch()` updates `given_name`, `family_name`, `name`, `nickname` and `picture` [#30](https://github.com/auth0/myaccount-js/pull/30)
- `GoneError` (410) error type, thrown by `profile.get()` and `profile.patch()` [#30](https://github.com/auth0/myaccount-js/pull/30)

## [v1.0.0-beta.3](https://github.com/auth0/myaccount-js/tree/v1.0.0-beta.3) (2026-11-12)

[Full Changelog](https://github.com/auth0/myaccount-js/compare/v1.0.0-beta.2...v1.0.0-beta.3)

### Features

- New `consents` client on `MyAccountClient` with `list()`, `get()`, `decide()`, `listSigningKeys()`, `createSigningKey()`, `getSigningKey()` and `deleteSigningKey()` for reviewing and deciding consent requests and managing consent signing keys, along with the related `Consent`, `ConsentDetails`, `ConsentSigningKey` and JWK types [#27](https://github.com/auth0/myaccount-js/pull/27)
- `ConflictError` (409) and `UnprocessableEntityError` (422) error types. `authenticationMethods.delete()`, `connectedAccounts.complete()` and `consents.decide()` now throw `ConflictError`, and `consents.createSigningKey()` throws `UnprocessableEntityError` [#27](https://github.com/auth0/myaccount-js/pull/27)
- `additionalBodyParameters` request option to spread extra parameters into the request body [#27](https://github.com/auth0/myaccount-js/pull/27)
- `MyAccountError.requestId` getter that returns the request ID from the response headers [#27](https://github.com/auth0/myaccount-js/pull/27)

### Fixes

- Error `name` is now a fixed string instead of `constructor.name`, so it stays correct in minified builds [#27](https://github.com/auth0/myaccount-js/pull/27)

### Breaking

- Removed the `webauthn-platform` and `webauthn-roaming` variants from `CreateAuthenticationMethodRequestContent`, and removed the `CreateWebAuthnPlatformAuthenticationMethod` and `CreateWebAuthnRoamingAuthenticationMethod` types [#27](https://github.com/auth0/myaccount-js/pull/27)

## [v1.0.0-beta.2](https://github.com/auth0/myaccount-js/tree/v1.0.0-beta.2) (2026-05-28)

[Full Changelog](https://github.com/auth0/myaccount-js/compare/v1.0.0-beta.1...v1.0.0-beta.2)

### Features

- `authenticationMethods.list()` accepts a new optional `type` parameter (typed as `ListAuthenticationMethodsRequestParameters`) to filter results by factor type, e.g., `password`, `passkey`, `email`, `phone`, `totp`, `push-notification`, `recovery-code` [#18](https://github.com/auth0/myaccount-js/pull/18)

### Breaking

- `authenticationMethods.list()` signature changed from `list(requestOptions?)` to `list(request = {}, requestOptions?)`. Callers passing `requestOptions` positionally must update to pass the new `request` argument first [#18](https://github.com/auth0/myaccount-js/pull/18)
- `AuthenticationMethodWebAuthn.key_id` and `public_key` changed from required `string` to optional `string | undefined` [#18](https://github.com/auth0/myaccount-js/pull/18)

## [v1.0.0-beta.1](https://github.com/auth0/myaccount-js/tree/v1.0.0-beta.1) (2026-04-29)

[Full Changelog](https://github.com/auth0/myaccount-js/compare/v1.0.0-beta.0...v1.0.0-beta.1)

### Features

- Authentication method types now use discriminated unions with a `type` field for variant selection (e.g., `AuthenticationMethod.Password`, `AuthenticationMethod.Passkey`) [#16](https://github.com/auth0/myaccount-js/pull/16)
- New `QueryStringBuilder` with fluent API for constructing query strings, supporting repeat and comma-separated array formats [#16](https://github.com/auth0/myaccount-js/pull/16)
- `CreateAuthenticationMethodRequestContent` now requires a `type` discriminator field [#16](https://github.com/auth0/myaccount-js/pull/16)
- New `UnsupportedMediaTypeError` (415) error type [#15](https://github.com/auth0/myaccount-js/pull/15)
- New `CreatePasswordAuthenticationMethod` type with connection and identity support [#15](https://github.com/auth0/myaccount-js/pull/15)
- New `VerifyPasswordAuthenticationMethod` type for password change verification flows [#15](https://github.com/auth0/myaccount-js/pull/15)
- Password policy types: `PasswordAuthenticationMethodPolicy`, `PasswordComplexityPolicy`, `PasswordDictionaryPolicy`, `PasswordHistoryPolicy`, `PasswordProfileDataPolicy`, and related enums [#15](https://github.com/auth0/myaccount-js/pull/15)
- New `PasswordCreationResponse` type returned when creating password authentication methods [#15](https://github.com/auth0/myaccount-js/pull/15)
- New `Connection` and `IdentityUserId` types for identity provider associations [#15](https://github.com/auth0/myaccount-js/pull/15)
- Passthrough `fetch()` method on `MyAccountClient` for making requests to endpoints not yet supported in the SDK [#15](https://github.com/auth0/myaccount-js/pull/15)
- Structured logging support via `logging` option on client configuration [#15](https://github.com/auth0/myaccount-js/pull/15)

### Fixes

- Custom fetcher now delegates to `core.fetcher` for proper header serialization, retries, timeouts, and error handling [#15](https://github.com/auth0/myaccount-js/pull/15)
- Placeholder `Authorization: Bearer ` header is now stripped in fetcher-only mode to avoid interfering with user-provided auth [#15](https://github.com/auth0/myaccount-js/pull/15)

### Breaking

- `AuthenticationMethod` union variants moved to namespaced interfaces (e.g., `AuthenticationMethodPassword` is now `AuthenticationMethod.Password`) [#16](https://github.com/auth0/myaccount-js/pull/16)
- Removed standalone `CreateEmailAuthenticationMethod` and `CreatePhoneAuthenticationMethod` types in favor of the unified discriminated union [#16](https://github.com/auth0/myaccount-js/pull/16)
- `queryParameters` on the fetcher is deprecated in favor of pre-built `queryString` [#16](https://github.com/auth0/myaccount-js/pull/16)
- Client resource classes renamed: `AuthenticationMethods` to `AuthenticationMethodsClient`, `ConnectedAccounts` to `ConnectedAccountsClient`, `Factors` to `FactorsClient` [#15](https://github.com/auth0/myaccount-js/pull/15)
- `token` removed from `BaseClientOptions` interface, now provided via `BearerAuthProvider.AuthOptions` [#15](https://github.com/auth0/myaccount-js/pull/15)
- `GoogleAccessTypeEnum` type removed [#15](https://github.com/auth0/myaccount-js/pull/15)
- `access_type` and `scope` properties removed from `AuthorizationParams` [#15](https://github.com/auth0/myaccount-js/pull/15)
- `AccessTypeEnum` and `ConnectedAccountAccessTypeEnum` changed from plain string literals to const object enums [#15](https://github.com/auth0/myaccount-js/pull/15)

## [v1.0.0-beta.0](https://github.com/auth0/myaccount-js/tree/v1.0.0-beta.0) (2025-11-07)

**Initial beta release of Auth0 MyAccount JavaScript SDK**

### Features

- Complete MyAccount API client implementation
- TypeScript support with full type coverage
- Automatic scope-aware token supplier
- Support for custom fetcher implementations
- Built-in telemetry and error handling
- Dual package support (CommonJS and ESM)
- Comprehensive API documentation

### API Support

- Authentication Methods management
- MFA Factors enrollment
- Connected Accounts management

### Developer Experience

- Scope-aware token supplier with Auth0 SPA SDK integration
- Flexible authentication patterns (token-based and custom fetcher)
- Strong TypeScript types for all API operations
- Built-in retry logic and error handling
- Automatic Auth0-Client telemetry headers
