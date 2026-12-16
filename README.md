> ⚠️ **这是个人 fork，仅用于自动编译官方未提供的 Windows ARM64 原生版 osu!lazer。**
>
> - 上游原仓库：[ppy/osu](https://github.com/ppy/osu)。本 fork 不参与上游开发，也不接受 PR。
> - **下载**：到 [Releases](https://github.com/QianFengMax/osu-lazer-win-arm64/releases) 取最新的 `osu-win-arm64-Setup.exe`（或便携版 zip）。
> - **适用设备**：仅 Windows on ARM（骁龙 X 系列等 ARM64 设备）。x64 电脑请用[官方版](https://osu.ppy.sh/home/download)。
>
> ## 自动构建
>
> - `.github/workflows/sync-upstream-release.yml`：每 6 小时检查上游 [ppy/osu](https://github.com/ppy/osu) 的最新 **stable release**，若本仓库尚无该版本的 `arm64-<tag>` Release，则自动编译发布。也可在 Actions 页手动 Run。
> - `.github/workflows/build-windows.yml`：实际编译流程，在 `windows-11-arm` 原生 ARM64 runner 上 `dotnet publish -r win-arm64` + Velopack 打包成安装器，并发布到本仓库 Releases。
> - 本仓库不存放上游源码，编译时按需从 `ppy/osu` 拉取对应 tag，避免与上游分叉维护。仓库内其余上游 workflow（测试/部署等）均已禁用，只保留 arm64 编译。
>
> ## 已内置修复
>
> - **声音修复**：ARM64 官方原生库不含 `basswasapi.dll`，而上游 `osu.Game` 默认开启"实验性 WASAPI"，会导致启动无声。构建流程会在编译前把 `AudioUseExperimentalWasapi` 默认值改为 `false`（改用标准 BASS / WASAPI 共享输出），因此**下载安装后开箱即有声音**。相关逻辑见 `build-windows.yml` 的 "Patch audio" 步骤。
>
> ## 其它说明
>
> - 安装包**未签名**，Windows SmartScreen 会提示"未知发布者"，选择"更多信息 → 仍要运行"即可。
> - 安装/升级读取原有 `%APPDATA%\osu` 用户数据，不会清空；若曾手动把 `AudioUseExperimentalWasapi` 设为 True 导致无声，改成 False 即可（新版本已默认 False）。
>
> 以下为上游原始 README 内容，版权归 ppy Pty Ltd 及 osu! 贡献者所有。

---

<p align="center">
  <img width="500" alt="os
u! logo" src="assets/lazer.png">
</p>

# osu!


[![Build status](https://github.com/ppy/osu
/actions/workflows/ci.yml/badge.svg?branch=ma
ster&event=push)](https://github.com/ppy/osu/
actions/workflows/ci.yml)
[![GitHub release](
https://img.shields.io/github/release/ppy/osu
.svg)](https://github.com/ppy/osu/releases/la
test)
[![CodeFactor](https://www.codefactor.i
o/repository/github/ppy/osu/badge)](https://w
ww.codefactor.io/repository/github/ppy/osu)
[
![dev chat](https://discordapp.com/api/guilds
/188630481301012481/widget.png?style=shield)]
(https://discord.gg/ppy)
[![Crowdin](https://
d322cqt584bo4o.cloudfront.net/osu-web/localiz
ed.svg)](https://crowdin.com/project/osu-web)


A free-to-win rhythm game. Rhythm is just a
 *click* away!

This is the future �C and fi
nal �C iteration of the [osu!](https://osu.p
py.sh) game client which marks the beginning 
of an open era! Currently known by and releas
ed under the release codename "*lazer*". As i
n sharper than cutting-edge.

## Status

This
 project is under constant development, but w
e do our best to keep things in a stable stat
e. Players are encouraged to install from a r
elease alongside their stable *osu!* client. 
This project will continue to evolve until we
 eventually reach the point where most users 
prefer it over the previous "osu!stable" rele
ase.

A few resources are available as starti
ng points to getting involved and understandi
ng the project:

- Detailed release changelog
s are available on the [official osu! site](h
ttps://osu.ppy.sh/home/changelog/lazer).
- Yo
u can learn more about our approach to [proje
ct management](https://github.com/ppy/osu/wik
i/Project-management).
- Track our current ef
forts [towards improving the game](https://gi
thub.com/orgs/ppy/projects/7/views/6).

## Ru
nning osu!

If you are just looking to give t
he game a whirl, you can grab the latest rele
ase for your platform:

### Latest release:


| [Windows 10+ (x64)](https://github.com/ppy/
osu/releases/latest/download/install.exe) | m
acOS 12+ ([Intel](https://github.com/ppy/osu/
releases/latest/download/osu.app.Intel.zip), 
[Apple Silicon](https://github.com/ppy/osu/re
leases/latest/download/osu.app.Apple.Silicon.
zip)) | [Linux (x64)](https://github.com/ppy/
osu/releases/latest/download/osu.AppImage) | 
[iOS 13.4+](https://osu.ppy.sh/home/testfligh
t) | [Android 7+](https://github.com/ppy/osu/
releases/latest/download/sh.ppy.osulazer.apk)
 |
|-----------------------------------------
---------------------------------------------
|--------------------------------------------
---------------------------------------------
---------------------------------------------
---------------------------------------------
---------| ------------- | ------------- | --
----------- |

You can also generally downloa
d a version for your current device from the 
[osu! site](https://osu.ppy.sh/home/download)
.

If your platform is unsupported or not lis
ted above, there is still a chance you can ru
n the release or manually build it by followi
ng the instructions below.

**For iOS/iPadOS 
users**: The iOS testflight link fills up ver
y fast (Apple has a hard limit of 10,000 user
s). We reset it occasionally. Please do not a
sk about this. Check back regularly for link 
resets or follow [peppy](https://twitter.com/
ppy) on twitter for announcements. Our goal i
s to get the game on mobile app stores very s
oon so we don't have to live with this limita
tion.

## Developing a custom ruleset

osu! i
s designed to allow user-created gameplay var
iations, called "rulesets". Building one of t
hese allows a developer to harness the power 
of the osu! beatmap library, game engine, and
 general UX for a new style of gameplay. To g
et started working on a ruleset, we have some
 templates available [here](https://github.co
m/ppy/osu/tree/master/Templates).

You can se
e some examples of custom rulesets by visitin
g the [custom ruleset directory](https://gith
ub.com/ppy/osu/discussions/13096).

## Develo
ping osu!

### Prerequisites

Please make sur
e you have the following prerequisites:

- A 
desktop platform with the correct [.NET SDK](
https://dotnet.microsoft.com/download) instal
led.

When working with the codebase, we reco
mmend using an IDE with intelligent code comp
letion and syntax highlighting, such as the l
atest version of [Visual Studio](https://visu
alstudio.microsoft.com/vs/), [JetBrains Rider
](https://www.jetbrains.com/rider/), or [Visu
al Studio Code](https://code.visualstudio.com
/) with the [EditorConfig](https://marketplac
e.visualstudio.com/items?itemName=EditorConfi
g.EditorConfig) and [C# Dev Kit](https://mark
etplace.visualstudio.com/items?itemName=ms-do
tnettools.csdevkit) plugin installed.

### Do
wnloading the source code

Clone the reposito
ry:

```shell
git clone https://github.com/pp
y/osu
cd osu
```

To update the source code t
o the latest commit, run the following comman
d inside the `osu` directory:

```shell
git p
ull
```

### Building

#### From an IDE

You 
should load the solution via one of the platf
orm-specific `.slnf` files, rather than the m
ain `.sln`. This will reduce dependencies and
 hide platforms that you don't care about. Va
lid `.slnf` files are:

- `osu.Desktop.slnf` 
(most common)
- `osu.Android.slnf`
- `osu.iOS
.slnf`

Run configurations for the recommende
d IDEs (listed above) are included. You shoul
d use the provided Build/Run functionality of
 your IDE to get things going. When testing o
r building new components, it's highly encour
aged you use the `osu! (Tests)` project/confi
guration. More information on this is provide
d [below](#contributing).

To build for mobil
e platforms, you will likely need to run `sud
o dotnet workload restore` if you haven't don
e so previously. This will install Android/iO
S tooling required to complete the build.

##
## From CLI

You can also build and run *osu!
* from the command-line with a single command
:

```shell
dotnet run --project osu.Desktop

```

When running locally to do any kind of p
erformance testing, make sure to add `-c Rele
ase` to the build command, as the overhead of
 running with the default `Debug` configurati
on can be large (especially when testing with
 local framework modifications as below).

If
 the build fails, try to restore NuGet packag
es with `dotnet restore`.

### Testing with r
esource/framework modifications

Sometimes it
 may be necessary to cross-test changes in [o
su-resources](https://github.com/ppy/osu-reso
urces) or [osu-framework](https://github.com/
ppy/osu-framework). This can be quickly achie
ved using included commands:

Windows:

```ps

UseLocalFramework.ps1
UseLocalResources.ps1

```

macOS / Linux:

```ps
UseLocalFramework.
sh
UseLocalResources.sh
```

Note that these 
commands assume you have the relevant project
(s) checked out in adjacent directories:

```

|- osu            // this repository
|- osu-
framework
|- osu-resources
```

### Code anal
ysis

Before committing your code, please run
 a code formatter. This can be achieved by ru
nning `dotnet format` in the command line, or
 using the `Format code` command in your IDE.


We have adopted some cross-platform, compil
er integrated analyzers. They can provide war
nings when you are editing, building inside I
DE or from command line, as-if they are provi
ded by the compiler itself.

JetBrains ReShar
per InspectCode is also used for wider rule s
ets. You can run it from PowerShell with `.\I
nspectCode.ps1`. Alternatively, you can insta
ll ReSharper or use Rider to get inline suppo
rt in your IDE of choice.

## Contributing

W
hen it comes to contributing to the project, 
the two main things you can do to help out ar
e reporting issues and submitting pull reques
ts. Please refer to the [contributing guideli
nes](CONTRIBUTING.md) to understand how to he
lp in the most effective way possible.

If yo
u wish to help with localisation efforts, hea
d over to [crowdin](https://crowdin.com/proje
ct/osu-web).

Our team believes in **human co
ntributions**. Any contribution �C be it an 
issue report or a pull request �C which is c
reated by, documented by, or aided by AI/LLM 
usage will typically be **closed and locked w
ithout further discussion**.

## Licence

*os
u!*'s code and framework are licensed under t
he [MIT licence](https://opensource.org/licen
ses/MIT). Please see [the licence file](LICEN
CE) for more information. [tl;dr](https://tld
rlegal.com/license/mit-license) you can do wh
atever you want as long as you include the or
iginal copyright and license notice in any co
py of the software/source.

Please note that 
this *does not cover* the usage of the "osu!"
 or "ppy" branding in any software, resources
, advertising or promotion, as this is protec
ted by trademark law.

Please also note that 
game resources are covered by a separate lice
nce. Please see the [ppy/osu-resources](https
://github.com/ppy/osu-resources) repository f
or clarifications.


