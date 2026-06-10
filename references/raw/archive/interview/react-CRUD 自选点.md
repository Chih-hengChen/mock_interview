# react-CRUD 自选点

> slug: ss8l0xr8dzmynqrq

使用 vite+react+tailwind 搭建前端工程

使用 Redux 以及 useState、useSelector 等 react hook 完成状态管理

使用 JWT+cookie 实现用户验证和登录

使用 react-flowbite 组件库进行界面美化。对常用的组件进行封装提升可读性

项目中的所有组件均使用 React 的函数组件，使用了一系列的 React Hook，例如 useState ,useEffect,useMemo ,useCallback.

项目对 Axios 进行了简易的封装，使用了 styled-components 库来编写 CSS.

对axios进行了二次封装，并添加了请求拦截器，便于统一处理相关信息。

采用组件化的开发方式，合理的将页面的模块或功能抽出对应的可复用组件。

使用图片懒加载延迟加载页面上的图片，减少了页面加载时间和网络带宽消耗。（你看看咋实现，如果准备调库就在前面写基于xxx实现

使用了 Redux-toolkit 来进行数据的统一管理。

使用 React Router 进行路由权限拦截和判断，并采用路由懒加载技术。

**使用 pnpm 或 nx 管理 monorepo 结构，统一管理多个子项目，便于模块化和依赖管理。**

**替换 Redux 为 Zustand，使状态管理更简洁。**

**关键点包括：**

- **简化 API、减少样板代码。**
- **提升指标可包括：组件渲染性能提升、状态更新响应速度加快等。**
- **迁移过程中，需逐步替换状态管理逻辑，并做好现有功能的回归测试。**