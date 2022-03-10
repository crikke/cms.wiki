# Content Versioning

ContentData exists in 2 different places, in `db.contentversion` & `db.content.$.data`. This denormalization is done because the published version is the most frequently needed. 

In contentmanagement API Version is required. This is because it removes logic otherwise needed for quering and updating ContentData.

Version is not needed in ContentDelivery API because it will only serve the published version which is set in `db.content.$.data`  