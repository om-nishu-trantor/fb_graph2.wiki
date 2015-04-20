###This document would explain some of the missing things that you would have been searching for.

```.reply!``` is no more needed, use ```.comment!``` instead
If you're using Graph API v2.1+, you don't need reply!.
Just do `comment!` on Comment object.

    FbGraph2.api_version = 'v2.1'
    FbGraph2::Comment#comment!


If you were using  ```FbGraph::InvalidSession``` or ```FbGraph::QueryConnection``` in FbGraph
Since FB now follows OAuth2 standard correctly, ```FbGraph2::Unauthorized``` should be enough for ```FbGraph::InvalidSession``` alternative.
FbGraph2 still has InvalidToken.

For FbGraph::QueryConnection, FQL itself is deprecated.