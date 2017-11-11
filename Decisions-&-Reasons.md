### Everflow modules will not contain js or css
Reason(JS): Allowing to include JavaScript in modules defeats a framework based around typescript. This also raises concerns about js library collisions. Just add the required libraries into your global assets/js folder. However, the best way would be to add the library required to your package.json file.

Reason(CSS): I believe this is just redundant. Add custom css for modules into a scss file. In your modules/assets/scss folder create an entry.scss and @import custom.scss or add to the entry.scss

### Everflow will not allow `<img>` tags with internal image assets
Reason: I believe that a developer/design should use CSS to include images. As such, using the default webpack config will not allow this; vue components with img tags containing src will not display correctly when compiled with internal image assets. However, external images such as static URLS are fine. 
