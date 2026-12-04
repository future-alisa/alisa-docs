---
editLink: false
---

# 统一账号与授权

> 本页由 `npm run api:sync` 生成，请勿手动修改。

- 服务注册名：`user-service`
- 源码：[alisa-cloud · 743ba63](https://github.com/future-alisa/alisa-cloud/tree/743ba632da16a31f214dd2e88ec3976059baea0c)
- servlet context-path：`/`
- 路径组合数：102

路径已包含服务 context-path，不包含环境域名及入口代理前缀。它是源码索引，不代表功能已启用或已部署，详见 [覆盖范围](/api/)。

## AccountSecurityPages

启用条件：`alisa.oauth.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/oauth/account/security` | [security](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AccountSecurityPages.java#L49) |
| `POST` | `/oauth/account/security/disable` | [disable](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AccountSecurityPages.java#L96) |
| `POST` | `/oauth/account/security/enable` | [enable](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AccountSecurityPages.java#L88) |
| `POST` | `/oauth/account/security/start` | [start](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AccountSecurityPages.java#L77) |

## AdminAccountSettings

启用条件：`alisa.oauth.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/api/v1/user/account-settings` | [settings](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminAccountSettings.java#L54) |
| `POST` | `/api/v1/user/account-settings/tokens` | [create](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminAccountSettings.java#L99) |
| `DELETE` | `/api/v1/user/account-settings/tokens/{id}` | [revoke](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminAccountSettings.java#L112) |
| `POST` | `/api/v1/user/account-settings/totp/disable` | [disable](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminAccountSettings.java#L90) |
| `POST` | `/api/v1/user/account-settings/totp/enable` | [enable](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminAccountSettings.java#L80) |
| `POST` | `/api/v1/user/account-settings/totp/start` | [start](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminAccountSettings.java#L64) |

## AdminSessionController

启用条件：`alisa.oauth.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/oauth/admin/continue` | [continueToAdmin](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminSessionController.java#L45) |
| `GET` | `/oauth/admin/session` | [challenge](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminSessionController.java#L31) |
| `POST` | `/oauth/admin/session` | [session](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/AdminSessionController.java#L37) |

## AuthorizationController

启用条件：`alisa.authorization.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/api/v1/authorization/applications/{app}/roles` | [roles](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L69) |
| `DELETE` | `/api/v1/authorization/applications/{app}/roles/{role}` | [deleteRole](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L82) |
| `PUT` | `/api/v1/authorization/applications/{app}/roles/{role}` | [saveRole](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L75) |
| `DELETE` | `/api/v1/authorization/applications/{app}/roles/{role}/bindings` | [unbind](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L122) |
| `GET` | `/api/v1/authorization/applications/{app}/roles/{role}/bindings` | [bindings](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L109) |
| `PUT` | `/api/v1/authorization/applications/{app}/roles/{role}/bindings` | [bind](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L115) |
| `DELETE` | `/api/v1/authorization/applications/{app}/roles/{role}/grants` | [revoke](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L102) |
| `GET` | `/api/v1/authorization/applications/{app}/roles/{role}/grants` | [grants](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L89) |
| `PUT` | `/api/v1/authorization/applications/{app}/roles/{role}/grants` | [grant](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L95) |
| `POST` | `/api/v1/authorization/check` | [check](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/AuthorizationController.java#L37) |

## IdentityProviderController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/api/v1/user/identities` | [bindings](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/IdentityProviderController.java#L28) |
| `DELETE` | `/api/v1/user/identities/{providerId}` | [unbind](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/IdentityProviderController.java#L40) |
| `POST` | `/api/v1/user/identities/{providerId}` | [bind](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/IdentityProviderController.java#L33) |
| `GET` | `/api/v1/user/providers` | [providers](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/IdentityProviderController.java#L20) |
| `POST` | `/api/v1/user/signin/{providerId}` | [signin](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/IdentityProviderController.java#L23) |

## OAuthLoginPage

启用条件：`alisa.oauth.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/login` | [login](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/OAuthLoginPage.java#L44) |

## OAuthPages

启用条件：`alisa.oauth.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/oauth/apps` | [applications](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/OAuthPages.java#L42) |
| `POST` | `/oauth/apps` | [create](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/OAuthPages.java#L59) |
| `POST` | `/oauth/apps/disable` | [disable](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/OAuthPages.java#L66) |
| `GET` | `/oauth/connections` | [connections](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/OAuthPages.java#L70) |
| `POST` | `/oauth/connections/revoke` | [revoke](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/OAuthPages.java#L76) |
| `GET` | `/oauth/consent` | [consent](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/OAuthPages.java#L80) |

## OAuthResourceClients

启用条件：`alisa.oauth.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `POST` | `/api/v1/user/oauth/resource-clients` | [create](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/OAuthResourceClients.java#L20) |

## OrganizationController

启用条件：`alisa.tenancy.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/api/v1/user/organizations` | [list](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L38) |
| `POST` | `/api/v1/user/organizations` | [create](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L43) |
| `POST` | `/api/v1/user/organizations/activation` | [activate](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L73) |
| `POST` | `/api/v1/user/organizations/activation/code` | [sendCode](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L68) |
| `GET` | `/api/v1/user/organizations/{organization}/accounts` | [accounts](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L49) |
| `POST` | `/api/v1/user/organizations/{organization}/accounts` | [issue](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L55) |
| `DELETE` | `/api/v1/user/organizations/{organization}/accounts/{account}` | [cancel](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L62) |
| `POST` | `/api/v1/user/organizations/{organization}/accounts/{account}/actions` | [manage](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L23) |
| `POST` | `/api/v1/user/organizations/{organization}/accounts/{account}/tenants` | [assign](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L90) |
| `GET` | `/api/v1/user/organizations/{organization}/tenants` | [tenants](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L78) |
| `POST` | `/api/v1/user/organizations/{organization}/tenants` | [link](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/OrganizationController.java#L84) |

## PersonalTokenPages

启用条件：`alisa.oauth.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/oauth/account/tokens` | [list](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/PersonalTokenPages.java#L44) |
| `POST` | `/oauth/account/tokens` | [create](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/PersonalTokenPages.java#L138) |
| `POST` | `/oauth/account/tokens/{id}/revoke` | [revoke](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/oauth/PersonalTokenPages.java#L164) |

## TenantCapabilityController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/api/v1/user/tenancy` | [capability](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantCapabilityController.java#L9) |

## TenantController

启用条件：`alisa.tenancy.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/api/v1/user/tenants` | [list](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L64) |
| `POST` | `/api/v1/user/tenants` | [create](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L65) |
| `GET` | `/api/v1/user/tenants/platform` | [platformTenants](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L32) |
| `DELETE` | `/api/v1/user/tenants/platform/{tenant}` | [deleteTenant](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L46) |
| `PUT` | `/api/v1/user/tenants/platform/{tenant}/status` | [platformStatus](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L38) |
| `PUT` | `/api/v1/user/tenants/{tenant}` | [update](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L66) |
| `GET` | `/api/v1/user/tenants/{tenant}/applications` | [applications](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L87) |
| `POST` | `/api/v1/user/tenants/{tenant}/applications` | [application](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L92) |
| `DELETE` | `/api/v1/user/tenants/{tenant}/applications/{client}` | [disable](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L100) |
| `PUT` | `/api/v1/user/tenants/{tenant}/applications/{client}/approval` | [approve](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L99) |
| `POST` | `/api/v1/user/tenants/{tenant}/applications/{client}/secret` | [rotate](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L101) |
| `PUT` | `/api/v1/user/tenants/{tenant}/applications/{client}/settings` | [updateApplicationSettings](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L94) |
| `GET` | `/api/v1/user/tenants/{tenant}/audit` | [audit](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L106) |
| `GET` | `/api/v1/user/tenants/{tenant}/catalog` | [catalog](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L88) |
| `GET` | `/api/v1/user/tenants/{tenant}/invitation-candidates` | [invitationCandidates](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L74) |
| `GET` | `/api/v1/user/tenants/{tenant}/invitations` | [invitations](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L81) |
| `POST` | `/api/v1/user/tenants/{tenant}/invitations` | [invite](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L80) |
| `POST` | `/api/v1/user/tenants/{tenant}/invitations/accept` | [accept](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L83) |
| `DELETE` | `/api/v1/user/tenants/{tenant}/invitations/{invitation}` | [cancelInvitation](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L82) |
| `GET` | `/api/v1/user/tenants/{tenant}/members` | [members](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L73) |
| `DELETE` | `/api/v1/user/tenants/{tenant}/members/{member}` | [remove](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L85) |
| `PUT` | `/api/v1/user/tenants/{tenant}/members/{member}` | [role](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L84) |
| `POST` | `/api/v1/user/tenants/{tenant}/owner` | [transfer](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L86) |
| `DELETE` | `/api/v1/user/tenants/{tenant}/permissions` | [revoke](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L105) |
| `GET` | `/api/v1/user/tenants/{tenant}/permissions` | [permissions](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L103) |
| `PUT` | `/api/v1/user/tenants/{tenant}/permissions` | [grant](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L104) |
| `POST` | `/api/v1/user/tenants/{tenant}/resource-clients` | [resource](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L102) |
| `POST` | `/api/v1/user/tenants/{tenant}/token` | [tenantToken](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantController.java#L67) |

## TenantPages

启用条件：`alisa.tenancy.enabled=true`。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/oauth/tenants` | [list](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L27) |
| `POST` | `/oauth/tenants` | [create](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L34) |
| `POST` | `/oauth/tenants/accept` | [accept](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L35) |
| `GET` | `/oauth/tenants/{tenant}` | [view](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L36) |
| `POST` | `/oauth/tenants/{tenant}/applications` | [app](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L82) |
| `POST` | `/oauth/tenants/{tenant}/applications/{client}/approval` | [approval](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L84) |
| `POST` | `/oauth/tenants/{tenant}/applications/{client}/disable` | [disable](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L85) |
| `POST` | `/oauth/tenants/{tenant}/applications/{client}/secret` | [rotate](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L86) |
| `GET` | `/oauth/tenants/{tenant}/audit` | [audit](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L88) |
| `POST` | `/oauth/tenants/{tenant}/invitations/{invitation}/cancel` | [cancel](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L78) |
| `POST` | `/oauth/tenants/{tenant}/invite` | [invite](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L76) |
| `POST` | `/oauth/tenants/{tenant}/member-role` | [role](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L77) |
| `POST` | `/oauth/tenants/{tenant}/owner` | [owner](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L80) |
| `POST` | `/oauth/tenants/{tenant}/permissions` | [permission](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L87) |
| `POST` | `/oauth/tenants/{tenant}/remove` | [remove](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L79) |
| `POST` | `/oauth/tenants/{tenant}/settings` | [settings](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/tenant/TenantPages.java#L81) |

## UserController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `POST` | `/api/v1/user/change-password` | [changePassword](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/UserController.java#L30) |
| `POST` | `/api/v1/user/change-password-email` | [changePasswordByEmail](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/UserController.java#L35) |
| `GET` | `/api/v1/user/health` | [health](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/UserController.java#L46) |
| `GET` | `/api/v1/user/profile` | [profile](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/UserController.java#L40) |
| `POST` | `/api/v1/user/send` | [sendResetCode](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/UserController.java#L24) |
| `POST` | `/api/v1/user/signin` | [signin](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/UserController.java#L18) |
| `POST` | `/api/v1/user/signup` | [signup](https://github.com/future-alisa/alisa-cloud/blob/743ba632da16a31f214dd2e88ec3976059baea0c/alisa-user/src/main/java/com/alisa/user/controller/UserController.java#L21) |
