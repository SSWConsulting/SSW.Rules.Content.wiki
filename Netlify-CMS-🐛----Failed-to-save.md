We are aware of this issue and have created an issue on the Netlify CMS repo. 
https://github.com/netlify/netlify-cms/issues/6116

To temporarily fix this issue, you need to re-create your fork of SSW.Rules.Content
Follow these steps:

1. Copy your changes from the Netlify CMS editor and paste them somewhere safe
1. Go to your fork e.g. https://github.com/bradystroud/SSW.Rules.Content (replace `bradystroud` with your username)
1. Click `fetch upstream`

![](https://github.com/SSWConsulting/SSW.Rules.Content/blob/b8aff0c56ff453f7f497388a71163c3354efa1f4/_docs/images/UpdateFork1.png)
**Figure: Fetch upstream button**

1. Click `Fetch and merge`

![](https://github.com/SSWConsulting/SSW.Rules.Content/blob/b8aff0c56ff453f7f497388a71163c3354efa1f4/_docs/images/UpdateFork2.png)
**Figure: Fetch and merge button**

1. Refresh Netlify CMS and try to save your changes again

