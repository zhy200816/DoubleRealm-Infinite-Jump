# CLion 开发指南 + 游戏集成教程

## 📌 目录
1. [CLion 环境配置](#clion-环境配置)
2. [在 CLion 中编译和运行](#在-clion-中编译和运行)
3. [代码编写和调试](#代码编写和调试)
4. [在游戏中使用 C++ 类](#在游戏中使用-c-类)

---

## 🛠️ CLion 环境配置

### 前置要求
- **CLion** 2023.3 或更高版本
- **Unreal Engine** 5.3 或更高版本
- **Visual Studio 2022** (C++ 工具)
- **Git**

### 步骤 1：在 CLion 中打开项目

```bash
1. 打开 CLion
2. File → Open
3. 选择 DoubleRealm-Infinite-Jump 文件夹
4. 点击 Open
```

### 步骤 2：配置 Unreal Engine 路径

```
File → Settings → Languages & Frameworks → C++ → Clangd
```

在设置中添加：
```
Executable: /path/to/UnrealEngine/Binaries/Linux/clangd
```

### 步骤 3：同步项目

CLion 会自动检测 Unreal 项目。如果没有自动识别：

```bash
# 在项目根目录执行
右键点击 CMakeLists.txt → Open In Terminal

# ��手动执行
cmake -B build -S .
```

### 步骤 4：配置构建工具链

```
File → Settings → Build, Execution, Deployment → Toolchains
```

选择：
- **Toolset**: Visual Studio 2022
- **CMake**: 自动检测或指定路径
- **Make**: 选择 mingw32-make 或 ninja

---

## 🔨 在 CLion 中编译和运行

### 方法 1：使用 CMake 编译

#### 1.1 生成项目文件

```bash
# 在 CLion 中打开终端（Tools → Terminal）
# 或在项目根目录打开命令行

# Windows
.\GenerateProjectFiles.bat

# Linux/macOS
./GenerateProjectFiles.sh
```

#### 1.2 在 CLion 中编译

```
Build → Build Project
```

或按快捷键：
- **Windows/Linux**: `Ctrl + F9`
- **macOS**: `Cmd + F9`

#### 1.3 查看编译输出

编译结果会显示在底部的 **Build** 窗口：

```
[信息] CMake -- Configuring done: 0.234s
[信息] Built target DoubleRealm
========== Build: DoubleRealm (ALL_BUILD target) ========== (在 0.45 秒内)
```

### 方法 2：直接在编辑器中运行

#### 2.1 配置运行配置

```
Run → Edit Configurations
```

创建新配置：
- **类型**: Custom Build Application
- **名称**: UE5 Editor
- **可执行文件**: `Engine/Binaries/Win64/UE4Editor.exe`
- **参数**: `DoubleRealm.uproject -editor`
- **工作目录**: 项目根目录

#### 2.2 运行游戏

```
Run → Run 'UE5 Editor'
```

或按快捷键：
- **Windows/Linux**: `Shift + F10`
- **macOS**: `Ctrl + R`

---

## 🐛 代码编写和调试

### 在 CLion 中编写 C++ 代码

#### 1. 打开文件

```
Source/DoubleRealm/Player/PlayerCharacter.h
Source/DoubleRealm/Player/PlayerCharacter.cpp
```

#### 2. CLion 代码补全功能

CLion 提供强大的代码补全：

```cpp
// 输入时会自动显示补全建议
APlayerCharacter::APlayerCharacter()
{
    // 输入 "Get" 会显示所有 Get 开头的函数
    GetCharacterMovement()->
    //     ↑ 按 Ctrl + Space 触发补全
}
```

#### 3. 导航和搜索

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + F` | 在文件中查找 |
| `Ctrl + H` | 查找和替换 |
| `Ctrl + Shift + F` | 全局查找 |
| `Ctrl + Shift + R` | 全局替换 |
| `Ctrl + G` | 跳转到行号 |
| `Ctrl + B` | 跳转到声明 |

### 调试 C++ 代码

#### 1. 添加断点

```cpp
// 在行号处点击，添加红色圆点
void APlayerCharacter::StartJump()
{
    if (!bIsJumping)
    {
        bIsJumping = true;  // ← 点击这里添加断点
        CurrentJumpTime = 0.0f;
        ConsecutiveJumps++;
    }
}
```

#### 2. 启动调试

```
Run → Debug 'UE5 Editor'
```

或按快捷键：
- **Windows/Linux**: `Shift + F9`
- **macOS**: `Ctrl + D`

#### 3. 调试窗口

当程序停在断点时：

```
Variables    - 查看当前变量值
Watches      - 添加监听变量
Call Stack   - 查看调用栈
Frames       - 查看各帧信息
```

#### 4. 调试操作

| 快捷键 | 操作 |
|--------|------|
| `F10` | 单步执行（跳过函数调用） |
| `F11` | 单步执行（进入函数调用） |
| `Shift + F8` | 执行到返回 |
| `F9` | 继续执行 |

---

## 🎮 在游戏中使用 C++ 类

### 方法 1：通过蓝图使用 C++ 类（推荐用于初学者）

#### 1.1 创建蓝图类

```
1. 在 Content Browser 中右键
2. Create New → Blueprint Class
3. 搜索 "PlayerCharacter"
4. 选择 PlayerCharacter 作为父类
5. 命名为 "BP_PlayerCharacter"
6. 点击 Create Blueprint Class
```

#### 1.2 在蓝图中调整参数

```
在蓝图编辑器中：

Details 面板 → Character 部分：
- Jump Force: 1000
- Max Jump Hold Time: 1.0
- Gravity Scale: 2.0
- Max Air Speed: 800

Movement 部分：
- Walk Speed: 600
- Sprint Speed: 1000
```

#### 1.3 将蓝图放入��卡

```
1. 打开关卡编辑器
2. Content Browser 中找到 BP_PlayerCharacter
3. 拖拽到关卡中
4. 调整位置和旋转
```

### 方法 2：直接在关卡中使用 C++ 类

#### 2.1 在关卡中放置角色

```
1. 打开关卡编辑器
2. Place Actors 面板 → Search
3. 搜索 "PlayerCharacter"
4. 点击放置
```

#### 2.2 配置游戏模式

```
World Settings (Window → World Settings) → Game Mode

Game Mode Class: DoubleRealmGameMode
Default Pawn Class: PlayerCharacter
Player Controller Class: PlayerController
```

#### 2.3 设置输入映射

```
Edit → Project Settings → Input

添加以下映射：
- Move Forward (W 键) → Value: 1.0
- Move Backward (S 键) → Value: -1.0
- Move Right (D 键) → Value: 1.0
- Move Left (A 键) → Value: -1.0
- Look Right (鼠标 X) → Scale: 1.0
- Look Up (鼠标 Y) → Scale: -1.0
- Jump (空格键) → Value: 1.0
```

### 方法 3：在代码中动态生成

#### 3.1 在 GameMode 中生成

```cpp
// DoubleRealmGameMode.cpp
void ADoubleRealmGameMode::SpawnCharacters()
{
    if (GetWorld() != nullptr)
    {
        FVector PrimarySpawnLocation = FVector(0.0f, -100.0f, 100.0f);
        FRotator SpawnRotation = FRotator::ZeroRotator;
        
        // 使用 SpawnActor 模板函数
        PrimaryCharacter = GetWorld()->SpawnActor<APlayerCharacter>(
            APlayerCharacter::StaticClass(),
            PrimarySpawnLocation,
            SpawnRotation
        );
        
        if (PrimaryCharacter)
        {
            PrimaryCharacter->SetCharacterType(ECharacterType::ECT_Primary);
            UE_LOG(LogTemp, Warning, TEXT("Primary character spawned at %s"),
                *PrimarySpawnLocation.ToString());
        }
    }
}
```

---

## 🔗 完整工作流示例

### 场景：添加新的跳跃特效

#### 步骤 1：在 CLion 中编辑代码

```cpp
// PlayerCharacter.h 中添加
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Effects")
class UParticleSystem* JumpEffect;

UFUNCTION(BlueprintCallable, Category = "Effects")
void PlayJumpEffect();
```

```cpp
// PlayerCharacter.cpp 中实现
void APlayerCharacter::PlayJumpEffect()
{
    if (JumpEffect && GetWorld())
    {
        UGameplayStatics::SpawnEmitterAtLocation(
            GetWorld(),
            JumpEffect,
            GetActorLocation(),
            GetActorRotation()
        );
    }
}

void APlayerCharacter::ApplyJumpForce()
{
    FVector JumpVelocity = GetCharacterMovement()->Velocity;
    JumpVelocity.Z = JumpForce;
    GetCharacterMovement()->Velocity = JumpVelocity;
    
    PlayJumpEffect();  // ← 新增效果调用
}
```

#### 步骤 2：在 CLion 中编译

```
Build → Build Project (Ctrl + F9)
```

等待编译完成...

#### 步骤 3：在编辑器中测试

```
Run → Run 'UE5 Editor' (Shift + F10)
```

编辑器启动后：

```
1. 打开 Content Browser
2. 双击 BP_PlayerCharacter 蓝图
3. Details 面板找到 Effects 部分
4. Jump Effect 下拉菜单选择粒子效果
5. 运行游戏测试
```

#### 步骤 4：保存和提交

```bash
# 在 CLion 终端中
git add .
git commit -m "Add jump effect to PlayerCharacter"
git push origin main
```

---

## 📋 常见问题排查

### Q1：CLion 无法识别 Unreal 代码

**解决方案**：
```
File → Settings → Languages & Frameworks → C++

Toolchain: 选择 Visual Studio 2022
CMake: 检查是否正确配置
IntelliSense engine: 选择 clangd
```

然后重新加载项目：
```
File → Reload CMake Project
```

### Q2：编译错误：找不到头文件

**原因**：CMake 配置不正确

**解决方案**：
```bash
# 清除旧的构建文件
rm -rf build/
rm -rf Binaries/
rm -rf Intermediate/

# 重新生成项目文件
.\GenerateProjectFiles.bat  # Windows
./GenerateProjectFiles.sh   # Linux/macOS

# 在 CLion 中重新加载
File → Reload CMake Project
```

### Q3：游戏运行后看不到角色

**原因**：
1. 游戏模式未配置
2. 角色未正确生成
3. 相机配置问题

**解决方案**：
```
1. World Settings → Game Mode → 设置为 DoubleRealmGameMode
2. 检查 SpawnCharacters() 函数是否被调用
3. 调整相机距离：CameraBoom→TargetArmLength = 600.0f
```

### Q4：跳跃不工作

**原因**：输入映射未设置

**解决方案**：
```
Edit → Project Settings → Input

添加 IA_Jump (Input Action)：
Key: Space
Scale: 1.0

在 PlayerCharacter.cpp SetupPlayerInputComponent 中检查映射
```

---

## 📚 快速参考表

### CLion 快捷键
| 操作 | 快捷键 |
|-----|--------|
| 编译 | `Ctrl + F9` |
| 运行 | `Shift + F10` |
| 调试 | `Shift + F9` |
| 代码补全 | `Ctrl + Space` |
| 跳转定义 | `Ctrl + B` |
| 查找引用 | `Ctrl + Alt + F7` |
| 重命名 | `Shift + F6` |
| 格式化代码 | `Ctrl + Alt + L` |

### 编译阶段
```
1️⃣ 预处理       (Preprocessing)
2️⃣ 编译         (Compilation)
3️⃣ 汇编         (Assembly)
4️⃣ 链接         (Linking)
5️⃣ 生成可执行文件 (Output)
```

### 调试阶段
```
1️⃣ 设置断点
2️⃣ 启动调试
3️⃣ 程序暂停在断点
4️⃣ 检查变量值
5️⃣ 单步执行或继续
```

---

## 🎯 下一步

1. ✅ **完成基础设置**：CLion + UE5 配置
2. ✅ **编写第一个功能**：跳跃机制
3. ✅ **在蓝图中使用**：创建 BP_PlayerCharacter
4. ✅ **测试游戏**：在编辑器中运行
5. ⏭️ **添加更多内容**：关卡、解谜、效果等

---

**祝开发顺利！有任何问题欢迎随时提问！** 🚀
