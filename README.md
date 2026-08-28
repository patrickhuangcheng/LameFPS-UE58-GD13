# LameFPS — VFS GD13 "Unreal 1"

VFS（Vancouver Film School）GD13 班 **Unreal 1** 课程配套工程 "Lame FPS" Demo。
作者：HUANG Cheng — patrick.huangcheng@gmail.com

- Unreal Engine **5.8**
- UE5 **First Person 模板** + Animation Starter Pack
- **纯 Blueprint** 工程，无 C++（没有 `Source/`）
- 关卡使用 One File Per Actor（`__ExternalActors__`）

## 渐进式课程快照

这个仓库是**一条线性历史**：每节课的工程状态是一次提交，用 tag 标出。
不是 6 个并列的文件夹 —— 想看某节课，直接切到对应 tag。

| Tag | 课程 | 内容 |
|---|---|---|
| `lesson-1` | Lesson 1 | Intro |
| `lesson-2` | Lesson 2 | Character / Control / Camera I |
| `lesson-3` | Lesson 3 | Character / Control / Camera II |
| `lesson-4` | Lesson 4 | WeaponGuns I |
| `lesson-5` | Lesson 5 | WeaponGuns II |
| `lesson-6` | Lesson 6 | WeaponGuns III |
| `lesson-7` | Lesson 7 | GameLevel |

## 怎么用

拿到第 N 课的工程：

```bash
git clone <repo-url>
cd LameFPS-UE58
git checkout lesson-3          # 换成你要的那一课
```

然后用 **UE 5.8** 打开根目录的 `.uproject`。

看某节课到底加了什么（这就是线性历史的意义）：

```bash
git diff lesson-2 lesson-3 --stat
```

回到最新一课：

```bash
git checkout main
```

> `lesson-1` 里工程文件叫 `LameFPSGD13.uproject`，从 `lesson-2` 起改名为 `LameFPS.uproject`——沿用课堂上的原始文件名，未作改动。

## 没有入库的东西

`Intermediate/`、`Saved/`、`DerivedDataCache/` 以及各课的 `.zip` 打包都被 `.gitignore` 排除了——都是引擎生成物，第一次打开工程会自动重建。

## 资产授权

工程包含 Epic 的 First Person 模板与 Animation Starter Pack 资产，遵循 Epic Content License 使用，仅供本课程教学。**请勿将这些资产从工程中抽出单独再分发。**
