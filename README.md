# YogaKOL - 瑜伽裤博主订阅社区

一个类似OnlyFans的KOL订阅社区，主打瑜伽裤博主和粉丝。博主可以发布动态，免费和收费内容，用户可以订阅和付费。

## 功能特点

### 用户功能
- 注册/登录（支持普通用户和博主两种角色）
- 个人资料管理
- 浏览和发现博主
- 订阅喜欢的博主
- 查看免费内容
- 付费解锁独家内容
- 支持多种支付方式（信用卡、支付宝、微信支付）

### 博主功能
- 个人资料管理
- 发布免费和付费内容
- 管理订阅计划
- 查看粉丝数据
- 内容分析

### 管理员功能
- 用户和博主管理
- 内容审核
- 交易管理
- 系统设置
- 数据统计和分析

## 技术栈

- **前端**: Next.js 14 + TypeScript + Tailwind CSS
- **后端**: Node.js + Express + MongoDB
- **认证**: Auth0
- **支付**: Stripe
- **部署**: Vercel / Netlify

## 安装步骤

1. **克隆项目**
   ```bash
   git clone <repository-url>
   cd kol-subscription-platform
   ```

2. **安装依赖**
   ```bash
   npm install
   ```

3. **配置环境变量**
   创建 `.env.local` 文件，添加以下环境变量：
   ```env
   # Auth0 配置
   AUTH0_SECRET=
   AUTH0_BASE_URL=
   AUTH0_ISSUER_BASE_URL=
   AUTH0_CLIENT_ID=
   AUTH0_CLIENT_SECRET=

   # MongoDB 配置
   MONGODB_URI=

   # Stripe 配置
   STRIPE_SECRET_KEY=
   STRIPE_PUBLISHABLE_KEY=
   STRIPE_WEBHOOK_SECRET=

   # 其他配置
   NEXTAUTH_URL=
   ```

4. **运行开发服务器**
   ```bash
   npm run dev
   ```

5. **构建生产版本**
   ```bash
   npm run build
   ```

## 测试

1. **运行单元测试**
   ```bash
   npm run test
   ```

2. **运行 lint 检查**
   ```bash
   npm run lint
   ```

3. **运行类型检查**
   ```bash
   npm run typecheck
   ```

## 部署

### Vercel 部署
1. 登录 Vercel 账号
2. 导入项目仓库
3. 配置环境变量
4. 点击部署按钮

### Netlify 部署
1. 登录 Netlify 账号
2. 导入项目仓库
3. 配置环境变量
4. 设置构建命令为 `npm run build`
5. 设置发布目录为 `.next`
6. 点击部署按钮

## 项目结构

```
├── src/
│   ├── app/             # Next.js App Router
│   │   ├── page.tsx      # 首页
│   │   ├── login/        # 登录页面
│   │   ├── signup/       # 注册页面
│   │   ├── profile/      # 个人资料页面
│   │   ├── create/       # 内容发布页面
│   │   ├── explore/      # 发现页面
│   │   ├── creator/      # 博主主页
│   │   ├── payment/       # 支付页面
│   │   └── admin/         # 管理员后台
│   ├── components/       # 组件
│   ├── lib/             # 工具函数
│   ├── models/          # 数据模型
│   ├── pages/           # API 路由
│   │   └── api/          # API 端点
│   └── styles/          # 样式文件
├── public/              # 静态资源
├── .env.local           # 环境变量
├── next.config.js       # Next.js 配置
├── tailwind.config.js   # Tailwind CSS 配置
├── postcss.config.js    # PostCSS 配置
├── tsconfig.json        # TypeScript 配置
└── package.json         # 项目依赖
```

## 注意事项

1. **内容合规**: 确保所有内容符合法律法规和社区准则
2. **支付安全**: 确保支付流程安全可靠
3. **数据保护**: 保护用户隐私和数据安全
4. **性能优化**: 确保网站加载速度和响应时间
5. **SEO 优化**: 提高网站在搜索引擎中的排名

## 许可证

MIT License
