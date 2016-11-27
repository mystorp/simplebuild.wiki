`simplebuild` 默认的开发流程假定了这样一个前提，即：开发和部署。

开发的时候，所有的代码在开发目录（`css_dev_root`, `js_dev_root`）里面，在浏览器里面访问css, js资源的时候，访问的资源实际上都是开发目录里面的资源，也就是将 `css_url_prefix` 映射到 `css_dev_root`, 将 `js_url_prefix` 映射到 `js_dev_root`。例外的是，如果你指定了 `dev_route`, 访问 `dev_route` 只返回 `output` 动态缓存的内容。

部署的时候，所有的代码被压缩合并过了，并且放在部署目录（`css_dist_root`, `js_dist_root`）里面，在浏览器里面访问css，js资源的时候，访问的资源实际上是部署目录里面的资源，也就是将 `css_url_prefix` 映射到 `css_dist_root`, 将 `js_url_prefix` 映射到 `js_dist_root`。

