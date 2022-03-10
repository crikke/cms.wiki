# Content Versioning

In contentmanagement API Version is required. This is because it removes logic otherwise needed for quering and updating ContentData.

Version is not needed in ContentDelivery API because it will only serve the published version which is set in `db.content.data`  