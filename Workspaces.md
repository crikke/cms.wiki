Each workspace has its own configured locales & tags. 
A workspace contains related Content & Content types.

The reason why I implemented workspaces is because I thought that organizing content with a tree structure was not right and therefore chose a flat structure where content is with workspaces and tags.

Benefit of using a flat structure is that relations between different content is not one-to-many, but many-to-many. And organizing such content in a tree would mean that a generic content-type would be needed.

> In the future, webhooks & similar functionality will be created on workspaces,
