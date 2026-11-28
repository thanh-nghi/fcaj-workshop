---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Understand AWS AppSync architecture and fully managed GraphQL APIs supporting multiple data sources and real-time subscriptions.
* Build Velocity Template Language (VTL) Unit Resolvers directly integrated with Amazon DynamoDB for CRUD, pagination, and index-based queries.
* Apply Optimistic Concurrency Control (expectedVersion) and manipulate complex DynamoDB data structures (String Sets, List of Maps) via GraphQL.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Part 3: AWS AppSync & GraphQL – Overview & Preparation** <br>&emsp; + Study AWS AppSync architecture integrating DynamoDB, Lambda, and HTTP endpoints with flexible queries and real-time subscriptions <br>&emsp; + Provision the DynamoDB table AppSyncTutorial-Post using the provided CloudFormation template <br>&emsp; + Create GraphQL API AWSAppSyncTutorial (Design from scratch), define the initial schema, and attach Data Source PostDynamoDBTable with an IAM role | 30/11/2026 | 30/11/2026 | <https://000086.awsfcaj.com/> <br> <https://000086.awsfcaj.com/2-tutorial-dynamodb-resolvers/> |
| 3 | - **Part 3 (cont.): DynamoDB Resolvers – PutItem & GetItem** <br>&emsp; + Attach a VTL Unit Resolver to mutation addPost using a PutItem request mapping template and test creating posts in DynamoDB <br>&emsp; + Attach a VTL resolver to query getPost accepting parameter id mapped to GetItem to retrieve individual posts | 01/12/2026 | 01/12/2026 | <https://000086.awsfcaj.com/2-tutorial-dynamodb-resolvers/> |
| 4 | - **Part 3 (cont.): UpdateItem, Concurrency Control & DeleteItem** <br>&emsp; + Implement VTL resolver for updatePost using DynamoDB Update Expressions; enhance with partial updates and Optimistic Concurrency Control via expectedVersion <br>&emsp; + Add upvotePost and downvotePost mutations using the arithmetic ADD expression <br>&emsp; + Configure deletePost resolver with an expectedVersion condition to prevent deleting stale versions | 02/12/2026 | 02/12/2026 | <https://000086.awsfcaj.com/2-tutorial-dynamodb-resolvers/> |
| 5 | - **Part 3 (cont.): Paginated Scan & Index-Based Query** <br>&emsp; + Define PaginatedPosts type and query allPost(count, nextToken) with VTL mapping templates for limit and token-based pagination <br>&emsp; + Add query allPostsByAuthor(author, count, nextToken) targeting the DynamoDB author-index to filter posts by author | 03/12/2026 | 03/12/2026 | <https://000086.awsfcaj.com/2-tutorial-dynamodb-resolvers/> |
| 6 | - **Part 3 (cont.): Complex Data Objects & Resource Cleanup** <br>&emsp; + Set operations: add tags: [String!], implement query allPostsByTag (contains) and mutations addTag/removeTag (ADD/DELETE on String Set) <br>&emsp; + List of Maps operations: define Comment type (author, comment) and comments: [Comment!], implement addComment using DynamoDB list_append <br>&emsp; + Delete the AppSync GraphQL API, DynamoDB CloudFormation stack, and associated IAM Roles | 04/12/2026 | 04/12/2026 | <https://000086.awsfcaj.com/> |

### Week 12 Achievements:

* **AWS AppSync & VTL Mastery**: Designed GraphQL schemas and authored direct VTL mapping templates connecting AppSync to DynamoDB without an intermediate Lambda layer.
* **Querying & Concurrency Control**: Implemented full CRUD, nextToken pagination, Secondary Index queries (author-index), and conflict-free updates/deletes using expectedVersion.
* **Complex Data Manipulation**: Handled nested DynamoDB structures including String Sets (tags) and Lists of Maps (comments via list_append) directly in resolvers, followed by full resource cleanup.
