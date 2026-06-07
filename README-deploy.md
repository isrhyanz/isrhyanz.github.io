# Rhyan Zhang 个人主页快速上线

这是一个纯静态个人主页模板，只需要 `index.html` 就能发布到 GitHub Pages。

## 最快方法

1. 在 GitHub 新建仓库，仓库名建议用：

   ```txt
   你的GitHub用户名.github.io
   ```

   例如你的用户名如果是 `rhyan-zhang`，仓库名就是：

   ```txt
   rhyan-zhang.github.io
   ```

2. 把 `index.html` 上传到这个仓库的根目录。

3. 进入仓库的 `Settings` -> `Pages`。

4. 在 `Build and deployment` 里选择：

   ```txt
   Source: Deploy from a branch
   Branch: main
   Folder: /root
   ```

5. 保存后等一两分钟，访问：

   ```txt
   https://你的GitHub用户名.github.io
   ```

## 上线前要改的地方

在 `index.html` 里搜索并替换这些内容：

- `https://github.com/your-github-username`
- `your-email@example.com`
- `Project One`
- `Project Two`
- 两个项目的 GitHub 链接和介绍

## 和 GitHub 个人主页 README 的区别

- `README.md` 个人主页：显示在 GitHub profile 页面。
- `GitHub Pages` 网站：拥有独立网址，更像真正的网站。

最快可以两个都做：GitHub profile 放简短 README，GitHub Pages 放这个网站。
