> ### Contentful 
> Each space contains its own Content Types & Content, built for its individual needs & goals.
> 
> Contentful uses spaces to separate different contenttypes & purposes - 
> [Contentful - Spaces](https://www.contentful.com/help/spaces-and-organizations/#what-are-spaces-and-organizations)

> ### Optimizely 
> Each site still uses a shared database and the ContentTypes are shared among the sites. 
>
> In Optimizely, you can configure multiple sites -
> [Optimizely - Multisite](https://world.optimizely.com/documentation/developer-guides/digital-experience-platform/development-considerations/multisite-development/)


### 
In this CMS, a similar approach to Contentful is used rather than the way Optimizely does.


Pros doing it this way: 

#### Individual locale for different spaces

#### Flat structure instead of using a Content tree, where each content has a URL segment.
Usually in a Optimizely site, there exist empty container ContentTypes which only holds content. 
In a traditional CMS, a benefit of doing it this way is to get good URLs where each content has a UrlSegment. 

One problem of doing using a Tree structure is that usually grouping content by a single parent node is not sufficient.
An article about two subjects, which parent should it be under? Or should it be under one generic ArticleListPage?  
This also makes it harder for an editor when trying to find content that exists on different places. 


> Example could be a NewsArticleListPage where its childrens are NewsArticlePages.
> Then on a related page where you would like to present the NewsArticles, you would have a reference PropertyType
> on the related page referencing the NewsArticleListPage.
>
> With a flat structure, a space for News could be created. To get the News articles, each article can have tags and getting relevant articles you could query by tags