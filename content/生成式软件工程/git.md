---
created: 2026-12-03T11:05
updated: 2026-12-10T22:04
---

1. 查看有文件变化的提交
```
git log --oneline -- .  
```


2. 查看某一次提交修改了哪些文件
```
git show --stat 7bff401
```

3. 追一个文件的真正出生（代码考古）
```
git log --follow --diff-filter=A --format='%ad %h %s' --date=short -- 路径 | tail -1
```
坑：`--diff-filter=A` 只回答「这个**路径**何时新增」；文件被移动/改名过的话，查到的是搬家日不是生日（实例：dsh 的 packages/core 生于 06-11，06-20 才搬进分组目录）。`--follow` 跟踪改名/移动，两者合用才找到真正的首次实现。
