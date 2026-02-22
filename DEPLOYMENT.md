# 立即部署说明

## 问题背景
用户报告 https://fire13141.github.io/mission-control-center/ 返回404错误。
需要立即部署一个基础页面，确保网址可正常访问。

## 部署步骤

### 方法1：GitHub Web界面 (推荐)
1. 访问: https://github.com/fire13141/mission-control-center
2. 如果仓库不存在，先创建仓库: mission-control-center
3. 上传 `index.html` 和所有相关文件到仓库根目录
4. 进入仓库 Settings → Pages
5. 设置:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
6. 点击 Save
7. 等待1-5分钟，访问: https://fire13141.github.io/mission-control-center/

### 方法2：Git命令
```bash
# 克隆仓库 (如果已存在)
git clone https://github.com/fire13141/mission-control-center.git
cd mission-control-center

# 如果仓库不存在，先创建
# 1. 在GitHub网站创建 mission-control-center 仓库
# 2. 然后执行:
git init
git remote add origin https://github.com/fire13141/mission-control-center.git

# 复制文件
cp -r /tmp/mission-center-immediate-*/* .

# 提交并推送
git add .
git commit -m "立即部署任务控制中心基础页面"
git branch -M main
git push -u origin main
```

### 方法3：使用GitHub CLI
```bash
# 安装GitHub CLI后
gh repo create mission-control-center --public --clone
cd mission-control-center
cp -r /tmp/mission-center-immediate-*/* .
git add .
git commit -m "立即部署"
git push origin main
gh repo view --web
```

## 验证部署
部署完成后，访问:
- https://fire13141.github.io/mission-control-center/
- 应该能看到任务控制中心页面

## 故障排除

### 1. 404错误仍然存在
- 检查仓库名称是否正确: mission-control-center
- 检查Pages设置是否正确
- 等待5-10分钟，GitHub Pages需要时间部署

### 2. 样式丢失
- 检查CSS文件路径
- 确保所有文件都在仓库根目录

### 3. JS功能异常
- 检查浏览器控制台错误
- 确保JavaScript文件正确加载

## 后续更新
当完整版本开发完成后，只需替换 `index.html` 文件即可:
```bash
git add .
git commit -m "更新到完整版本"
git push origin main
```

## 紧急联系方式
如果部署遇到问题，立即检查:
1. 仓库是否存在
2. Pages是否启用
3. 文件是否在正确位置
4. 等待足够时间让GitHub部署完成
