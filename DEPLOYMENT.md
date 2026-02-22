# 部署说明

## 手动部署到GitHub Pages

### 方法1：通过GitHub Web界面
1. 创建新仓库：`Mission-Control-Center`
2. 上传所有文件到仓库
3. 进入仓库设置 → Pages
4. 选择分支：`main`
5. 选择文件夹：`/(root)`
6. 点击保存

### 方法2：通过Git命令
```bash
# 克隆仓库
git clone https://github.com/fire13141/Mission-Control-Center.git
cd Mission-Control-Center

# 复制文件
cp -r /tmp/mission-control-deploy/* .

# 提交并推送
git add .
git commit -m "部署OpenClaw任务控制中心v1.0"
git push origin main
```

## 自动部署脚本
运行以下命令自动部署：
```bash
bash deploy-mission-control.sh
```

## 验证部署
部署完成后，访问：
- https://fire13141.github.io/Mission-Control-Center/
- 应该能看到登录页面

## 故障排除
1. **404错误**：确保仓库名称正确，Pages设置正确
2. **样式丢失**：检查CSS文件路径
3. **JS错误**：检查浏览器控制台错误信息

## 更新部署
只需更新文件并重新推送即可：
```bash
git add .
git commit -m "更新功能"
git push origin main
```
