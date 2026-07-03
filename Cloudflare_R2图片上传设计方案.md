# 基于 Cloudflare R2 + Sharp 压缩的校园足球网图片上传方案（已完成）

本项目后端部署在 Vercel Serverless 环境下。针对本地 file 存储在临时容器中会丢失、以及 Base64 直接存入数据库导致数据臃肿和请求超限等问题，本方案采用 **Cloudflare R2（S3 兼容对象存储）** 作为云端持久存储介质，并在后端加入 **`sharp` 进行 WebP 图片格式压缩与尺寸裁剪**。

目前，本方案已全部实施完毕，并解决了本地调试时 JWT 鉴权的 401 冲突以及前台大图查看等系列问题。

---

## 1. 架构设计与数据流向

整个方案的数据流向与组件职责如下：

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 管理员
    participant Frontend as 管理后台 (sztufa.xyz/admin)
    participant Backend as 后端接口 (api.sztufa.xyz)
    participant CF_R2 as Cloudflare R2 存储桶
    participant DB as PostgreSQL 数据库
    actor Student as 学生端前台 (sztufa.xyz)

    Admin->>Frontend: 选择并上传图片文件 (如 team-logo.jpg)
    Frontend->>Backend: POST /api/v1/upload (FormData 携带二进制图片)
    Note over Backend: 1. Multer 在内存中接收 File<br/>2. Sharp 裁剪并压缩为 WebP Buffer
    Backend->>CF_R2: S3 PutObject (WebP 二进制流上传)
    CF_R2-->>Backend: 返回上传成功的 Object Key
    Backend-->>Frontend: 返回 CDN 访问绝对链接<br/>(https://assets.sztufa.xyz/team-logo-xxx.webp)
    Frontend->>Backend: POST /api/v1/teams (提交表单 JSON，teamLogo 字段填入上述链接)
    Backend->>DB: 保存球队信息，`teamLogo` 存储 CDN 路径字符串
    Student->>Student: 访问首页，点开球队详情
    Student->>CF_R2: 浏览器请求 https://assets.sztufa.xyz/team-logo-xxx.webp
    Note over CF_R2: Cloudflare CDN 全球边缘节点<br/>直接分发静态资源（不经过 Vercel）
    CF_R2-->>Student: 渲染图片，并支持点击触发大图预览
```

---

## 2. 方案核心优势

* **完全零存储与带宽成本**：
  Cloudflare R2 提供每月 **10GB 的免费存储空间**，并且 **不收取任何出口流量费用**（Egress Bandwidth）。即使学生端前台有大量访问，您也不需要为图片下载流量支付一分钱。
* **极速的全球 CDN 加速体验**：
  通过将自定义域名（如 `assets.sztufa.xyz`）绑定至 R2，图片将直接托管至 Cloudflare 全球边缘网络，图片下载请求完全不经过 Vercel Serverless，国内访问延迟更低且更稳定。
* **彻底避免数据库臃肿与请求溢出**：
  原本 3MB 的大图如果转为 Base64 会变成 4MB 的字符串，直接导致数据库膨胀和 API 请求 Body 限制报错。本方案通过 `sharp` 在**后端内存中自动进行等比例裁剪，并压缩转换为 `.webp` 格式**，单张图片体积可控制在 50~100KB 内，数据库仅存储 40 字节左右的 URL 字符串。
* **完全适配 Vercel Serverless 临时容器**：
  后端无需本地写磁盘，不需要持久文件系统，天然适配 Vercel 的微服务冷启动架构。
* **数据库 Schema 无需任何改动**：
  数据库中原有的 `teamLogo`、`photo` 等字段原本就是 `String` 类型，直接存入 CDN URL 即可，数据库层无痛过渡。

---

## 3. 具体实施代码实现

### 3.1 环境变量配置 (`.env`)
在 `sztufa-server/.env` 中配置 R2 信息：
```env
R2_ENDPOINT="https://d58f8ebcf3e9e10d217649fee2f6217b.r2.cloudflarestorage.com"
R2_ACCESS_KEY_ID="602b23f03573d2a968e8cdf88ff2d3ba"
R2_SECRET_ACCESS_KEY="81f24738a316f5aad32fe4ae04e21e19f7f81ef899ce7f0e720a3299744b433f"
R2_BUCKET_NAME="sztufa-assets"
R2_PUBLIC_URL="https://assets.sztufa.xyz"
```

### 3.2 后端代码实现 (`sztufa-server`)

#### 1. `upload.service.ts` (内存 WebP 压缩及 R2 上传)
```typescript
import { Injectable } from '@nestjs/common';
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import sharp from 'sharp';

@Injectable()
export class UploadService {
  private s3Client = new S3Client({
    region: 'auto',
    endpoint: process.env.R2_ENDPOINT,
    credentials: {
      accessKeyId: process.env.R2_ACCESS_KEY_ID,
      secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
    },
  });

  async uploadImage(file: Express.Multer.File): Promise<string> {
    // 1. 使用 sharp 压缩图片并转为 webp buffer
    const compressedBuffer = await sharp(file.buffer)
      .resize({ width: 1200, withoutEnlargement: true }) // 限制最大宽度为 1200 像素，防止超大图
      .webp({ quality: 80 }) // 转化为高压缩比的 WebP，品质设为 80
      .toBuffer();

    const fileKey = `${Date.now()}-${Math.random().toString(36).substring(2, 8)}.webp`;

    // 2. 上传至 Cloudflare R2
    await this.s3Client.send(new PutObjectCommand({
      Bucket: process.env.R2_BUCKET_NAME,
      Key: fileKey,
      Body: compressedBuffer,
      ContentType: 'image/webp',
    }));

    // 3. 返回公开的 CDN 绝对路径
    return `${process.env.R2_PUBLIC_URL}/${fileKey}`;
  }
}
```

#### 2. `upload.controller.ts` (JWT 鉴权拦截器)
```typescript
import { Controller, Post, UseInterceptors, UploadedFile, UseGuards, BadRequestException } from '@nestjs/common';
import { FileInterceptor } from '@nestjs/platform-express';
import { UploadService } from './upload.service';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';

@Controller('api/v1/upload')
export class UploadController {
  constructor(private readonly uploadService: UploadService) {}

  @UseGuards(JwtAuthGuard)
  @Post()
  @UseInterceptors(FileInterceptor('file'))
  async uploadFile(@UploadedFile() file: Express.Multer.File) {
    if (!file) {
      throw new BadRequestException('请选择要上传的文件');
    }
    if (!file.mimetype.startsWith('image/')) {
      throw new BadRequestException('只能上传图片文件');
    }
    const url = await this.uploadService.uploadImage(file);
    return {
      statusCode: 201,
      message: '图片上传成功',
      data: { url },
    };
  }
}
```

#### 3. 修复 401 登录失效 Bug (`auth.module.ts` & `jwt.strategy.ts`)
为解决本地调试时因异步时钟导致的 Token 签名校验失败错误，重构为异步加载配置：
* **`auth.module.ts`**：
  ```typescript
  JwtModule.registerAsync({
    imports: [ConfigModule],
    useFactory: async (configService: ConfigService) => ({
      secret: configService.get<string>('JWT_SECRET'),
      signOptions: { expiresIn: configService.get<string>('JWT_EXPIRES_IN') },
    }),
    inject: [ConfigService],
  })
  ```
* **`jwt.strategy.ts`**：
  ```typescript
  export class JwtStrategy extends PassportStrategy(Strategy) {
    constructor(
      private authService: AuthService,
      private configService: ConfigService,
    ) {
      super({
        jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
        ignoreExpiration: false,
        secretOrKey: configService.get<string>('JWT_SECRET'),
      });
    }
    // ...
  }
  ```

---

## 4. 前端管理后台修改 (`sztufa-admin`)

### 4.1 接口 BaseURL 动态切换
在 `src/api/service.ts` 和 `src/api/auth.ts` 中，使 `BASE_URL` 具备自适应本地/线上的功能，消除跨域与 Token 签名密钥冲突：
```typescript
const BASE_URL = window.location.hostname === 'localhost' 
  ? 'http://localhost:3001/api/v1' 
  : 'https://api.sztufa.xyz/api/v1';
```

### 4.2 图片上传 API 封装
```typescript
export const uploadApi = {
  upload: async (file: File): Promise<ApiResponse<{ url: string }>> => {
    const formData = new FormData();
    formData.append('file', file);
    
    const headers = new Headers();
    const token = localStorage.getItem('token');
    if (token) {
      headers.set('Authorization', `Bearer ${token}`);
    }

    const response = await fetch(`${BASE_URL}/upload`, {
      method: 'POST',
      headers,
      body: formData,
    });
    return handleResponse<ApiResponse<{ url: string }>>(response);
  },
};
```

---

## 5. 展示端大图查看升级 (`sztu-fa-web`)

在展示官网的球队详情卡片中，队徽、主/客场球衣均支持点击查看原图，效果如下：
* **`Teams.tsx`** 新增 `previewImage` 交互态：
  ```tsx
  const [previewImage, setPreviewImage] = useState<string | null>(null);
  ```
  在对应 `img` 上绑定 `onClick={() => setPreviewImage(imageUrl)}`，并在底部渲染遮罩层。
* **`Teams.css`** 追加了 `.imagePreviewOverlay` 磨砂背景、弹性缩放动画以及图片 Hover hover 微放大动效，优化交互体验。
