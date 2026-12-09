---
editLink: false
---

# 社区

> 本页由 `npm run api:sync` 生成，请勿手动修改。

- 服务注册名：`community-service`
- 源码：[ScienceCommunity · 34ade12](https://github.com/future-alisa/ScienceCommunity/tree/34ade122bd8b34b48b4a4480e3737ca801c3e97f)
- servlet context-path：`/community`
- 路径组合数：99

路径已包含服务 context-path，不包含环境域名及入口代理前缀。它是源码索引，不代表功能已启用或已部署，详见 [覆盖范围](/api/)。

## CategoryController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/category/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CategoryController.java#L42) |
| `POST` | `/community/category/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CategoryController.java#L36) |
| `GET` | `/community/category/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CategoryController.java#L18) |
| `POST` | `/community/category/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CategoryController.java#L30) |
| `GET` | `/community/category/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CategoryController.java#L24) |

## ChannelController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/channel/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelController.java#L59) |
| `POST` | `/community/channel/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelController.java#L53) |
| `GET` | `/community/channel/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelController.java#L29) |
| `GET` | `/community/channel/getAllByCommunityId` | [getAllByCommunityId](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelController.java#L35) |
| `POST` | `/community/channel/save` | [save](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelController.java#L18) |
| `POST` | `/community/channel/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelController.java#L47) |
| `DELETE` | `/community/channel/{id}` | [delete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelController.java#L24) |
| `GET` | `/community/channel/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelController.java#L41) |

## ChannelDiscussionController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/community/channel/{channelId}/access` | [access](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelDiscussionController.java#L15) |
| `POST` | `/community/channel/{channelId}/join` | [join](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelDiscussionController.java#L19) |
| `POST` | `/community/channel/{channelId}/leave` | [leave](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelDiscussionController.java#L21) |
| `GET` | `/community/channel/{channelId}/messages` | [history](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelDiscussionController.java#L23) |
| `POST` | `/community/channel/{channelId}/messages` | [send](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelDiscussionController.java#L28) |

## ChannelUserController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/channeluser/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelUserController.java#L55) |
| `POST` | `/community/channeluser/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelUserController.java#L49) |
| `GET` | `/community/channeluser/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelUserController.java#L25) |
| `GET` | `/community/channeluser/getAllByChannelId` | [getAllByChannelId](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelUserController.java#L31) |
| `POST` | `/community/channeluser/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelUserController.java#L43) |
| `DELETE` | `/community/channeluser/{id}` | [remove](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelUserController.java#L20) |
| `GET` | `/community/channeluser/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/ChannelUserController.java#L37) |

## CommentController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/comment/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommentController.java#L42) |
| `POST` | `/community/comment/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommentController.java#L36) |
| `GET` | `/community/comment/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommentController.java#L18) |
| `POST` | `/community/comment/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommentController.java#L30) |
| `GET` | `/community/comment/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommentController.java#L24) |

## CommunityController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/community/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L76) |
| `POST` | `/community/community/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L70) |
| `GET` | `/community/community/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L24) |
| `GET` | `/community/community/getAllByTag/{tagName}` | [getAllWithTag](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L37) |
| `GET` | `/community/community/getAllByUser` | [getAllByUser](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L30) |
| `POST` | `/community/community/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L49) |
| `GET` | `/community/community/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L43) |
| `POST` | `/community/community/{id}/cover` | [updateCover](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L55) |
| `PUT` | `/community/community/{id}/tags` | [updateTags](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L65) |
| `PUT` | `/community/community/{id}/visibility` | [updateVisibility](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityController.java#L60) |

## CommunityUserController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/community/communityuser/access` | [access](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L23) |
| `POST` | `/community/communityuser/add` | [add](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L46) |
| `DELETE` | `/community/communityuser/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L95) |
| `POST` | `/community/communityuser/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L89) |
| `GET` | `/community/communityuser/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L65) |
| `GET` | `/community/communityuser/getAllByCommunityId` | [getAllByCommunityId](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L71) |
| `POST` | `/community/communityuser/join` | [join](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L41) |
| `GET` | `/community/communityuser/roles` | [roles](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L31) |
| `POST` | `/community/communityuser/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L83) |
| `DELETE` | `/community/communityuser/{id}` | [remove](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L60) |
| `GET` | `/community/communityuser/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/CommunityUserController.java#L77) |

## DocumentController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/document/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L65) |
| `POST` | `/community/document/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L59) |
| `GET` | `/community/document/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L19) |
| `GET` | `/community/document/getAllByCommunityId` | [getAllByComunityId](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L25) |
| `POST` | `/community/document/save` | [save](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L43) |
| `POST` | `/community/document/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L37) |
| `DELETE` | `/community/document/{id}` | [delete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L54) |
| `GET` | `/community/document/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L31) |
| `PUT` | `/community/document/{id}/tags` | [updateTags](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentController.java#L49) |

## DocumentProposalController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/community/document-proposal/document/{id}` | [list](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentProposalController.java#L35) |
| `POST` | `/community/document-proposal/document/{id}` | [fork](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentProposalController.java#L40) |
| `GET` | `/community/document-proposal/document/{id}/settings` | [settings](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentProposalController.java#L25) |
| `PUT` | `/community/document-proposal/document/{id}/settings` | [settings](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentProposalController.java#L30) |
| `GET` | `/community/document-proposal/mine` | [mine](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentProposalController.java#L45) |
| `GET` | `/community/document-proposal/{id}` | [detail](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentProposalController.java#L50) |
| `PUT` | `/community/document-proposal/{id}` | [save](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentProposalController.java#L55) |
| `POST` | `/community/document-proposal/{id}/review` | [review](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/DocumentProposalController.java#L60) |

## InvitationController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `POST` | `/community/invitation/community` | [inviteJoinCommunity](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/InvitationController.java#L20) |

## LegacyDocumentController

兼容入口返回 **410 Gone**，请迁移到文档接口。

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `ANY` | `/community/basis` | [retired](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/LegacyDocumentController.java#L11) |
| `ANY` | `/community/basis/**` | [retired](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/LegacyDocumentController.java#L11) |
| `ANY` | `/community/case` | [retired](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/LegacyDocumentController.java#L11) |
| `ANY` | `/community/case/**` | [retired](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/LegacyDocumentController.java#L11) |
| `ANY` | `/community/post` | [retired](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/LegacyDocumentController.java#L11) |
| `ANY` | `/community/post/**` | [retired](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/LegacyDocumentController.java#L11) |

## MessageController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/message/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/MessageController.java#L42) |
| `POST` | `/community/message/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/MessageController.java#L36) |
| `GET` | `/community/message/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/MessageController.java#L18) |
| `POST` | `/community/message/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/MessageController.java#L30) |
| `GET` | `/community/message/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/MessageController.java#L24) |

## OAuthProfileController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `GET` | `/community/auth/profile` | [profile](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/OAuthProfileController.java#L13) |

## StorageController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `POST` | `/community/storage` | [upload](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/StorageController.java#L22) |
| `GET` | `/community/storage/read-url` | [readUrl](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/StorageController.java#L18) |
| `POST` | `/community/storage/read-urls` | [readUrls](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/StorageController.java#L14) |

## TagCommunityController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/tagcommunity/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagCommunityController.java#L42) |
| `POST` | `/community/tagcommunity/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagCommunityController.java#L36) |
| `GET` | `/community/tagcommunity/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagCommunityController.java#L18) |
| `POST` | `/community/tagcommunity/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagCommunityController.java#L30) |
| `GET` | `/community/tagcommunity/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagCommunityController.java#L24) |

## TagController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/tag/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagController.java#L42) |
| `POST` | `/community/tag/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagController.java#L36) |
| `GET` | `/community/tag/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagController.java#L18) |
| `POST` | `/community/tag/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagController.java#L30) |
| `GET` | `/community/tag/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagController.java#L24) |

## TagDocumentController

| HTTP | 服务 HTTP 路径 | 控制器方法 |
| --- | --- | --- |
| `DELETE` | `/community/tagdocument/batch-delete` | [batchDelete](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagDocumentController.java#L42) |
| `POST` | `/community/tagdocument/batch-upsert` | [batchUpsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagDocumentController.java#L36) |
| `GET` | `/community/tagdocument/getAll` | [getAll](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagDocumentController.java#L18) |
| `POST` | `/community/tagdocument/upsert` | [upsert](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagDocumentController.java#L30) |
| `GET` | `/community/tagdocument/{id}` | [getById](https://github.com/future-alisa/ScienceCommunity/blob/34ade122bd8b34b48b4a4480e3737ca801c3e97f/science_community/community_service/src/main/java/com/alisa/controller/TagDocumentController.java#L24) |
