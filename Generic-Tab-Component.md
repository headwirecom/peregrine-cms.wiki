# Description
The generic tab component is an easy way to display content in a tab-layout on the admin-ui.
Doesn't matter if you plan on horizontal or vertical layout.

There are actually two components. The generic tab component ([`tab`](https://github.com/headwirecom/peregrine-cms/blob/develop/admin-base/ui.apps/src/main/content/jcr_root/apps/admin/components/tab/template.vue)) and the tabwrapper ([`wrapper`](https://github.com/headwirecom/peregrine-cms/blob/develop/admin-base/ui.apps/src/main/content/jcr_root/apps/admin/components/tabswrapper/template.vue)).
The `tab` component must always be wrapped into a `wrapper`. Otherwise the content wont display properly and an error is thrown in the console.

> _The current default color-palette for it is open for improvement_

# Attributes
## Wrapper
* ### direction
  > Determines the layout direction
  * `horizontal` [default]
  * `vertical`
* ### classes
  > add custom classes
  * `any string`

## Tab
* ### label
  > Set the label of the tab-link. Leave empty for icon-only tab-link
  * `any string`
* ### title
  > Set the title of the tab-link. If left empty the `label` is used
  * `any string`
* ### icon 
  **requires [`iconLib`](https://github.com/headwirecom/peregrine-cms/wiki/Generic-Tab-Component#iconlib) to be set!**
  > Set the icon of the tab-link. Supported icons depend on chosen icon library. See `iconLib` for links to lists
  * `any strings` 
* ### iconLib
  > Define the icon library to be used
  * `materialize` ([list](https://material.io/resources/icons/?style=baseline))
  * `font-awesome` ([list](https://fontawesome.com/v4.7.0/icons/))
* ### classes
  > Set custom classes for tab-link
  * `any string`

# Example
## Code
```xml
<tabs-wrapper
  jcr:primaryType="nt:unstructured"
  sling:resourceType="admin/components/tabswrapper"
  direction="horizontal"> <!-- or 'vertical' for the Vertical example -->

    <tab-01 jcr:primaryType="nt:unstructured"
      sling:resourceType="admin/components/tab"
      label="tab-01 label"
      title="tab-01 title"
      icon="home"
      iconLib="font-awesome">
        <text jcr:primaryType="nt:unstructured"
          sling:resourceType="pagerendervue/components/base"
          text="This is tab-01 content"/>
    </tab-01>
  
    <tab-02 jcr:primaryType="nt:unstructured"
      sling:resourceType="admin/components/tab"
      label="tab-02 Label"
      title="tab-02 title (label only)">
        <text jcr:primaryType="nt:unstructured"
          sling:resourceType="pagerendervue/components/base"
          text="THE LABEL ONLY TAB!! This is tab-02 content"/>
    </tab-02>
    
    <tab-03 jcr:primaryType="nt:unstructured"
      sling:resourceType="admin/components/tab"
      title="tab-03 title (icon only)"
      icon="car"
      iconLib="font-awesome">
        <text jcr:primaryType="nt:unstructured"
          sling:resourceType="pagerendervue/components/base"
          text="THE ICON ONLY TAB!! This is tab-03 content"/>
    </tab-03>

</tabs-wrapper>
```
## Preview
### Horizontal
![tab-01-open.png](https://github.com/headwirecom/peregrine-cms/blob/develop/docs/img/generic-tab-component/tab-01-open.png)
![tab-02-open.png](https://github.com/headwirecom/peregrine-cms/blob/develop/docs/img/generic-tab-component/tab-02-open.png)
![tab-03-open.png](https://github.com/headwirecom/peregrine-cms/blob/develop/docs/img/generic-tab-component/tab-03-open.png)
### Vertical
![vertical-tab-02-open.png](https://github.com/headwirecom/peregrine-cms/blob/develop/docs/img/generic-tab-component/vertical-tab-02-open.png)