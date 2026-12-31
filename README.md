# FreeDV with FARGAN VOX (Intelligent Feature-Based VOX for RADE)
# FreeDV FARGAN VOX 搭載版（RADEモード向け高機能音声自動送受信）

[English](#english) | [日本語](#japanese)

---

<a name="english"></a>
## English

### Overview
This build introduces **FARGAN VOX**, an intelligent, low-latency Voice Operated Exchange (VOX) system designed specifically for FreeDV's **RADE (Radio Autoencoder)** mode. Instead of relying on simple audio volume thresholds, it analyzes **FARGAN vocoder speech features** (log energy and voicing correlation) at 10ms intervals to achieve accurate voice activity detection, clean turn-taking, and reduced transmitter thermal load.

### Key Features
* **Feature-Based Intelligent VOX (FARGAN):** Evaluates 10ms frame-level FARGAN speech features (log energy and voicing correlation) rather than simple audio amplitude, minimizing false triggers from ambient room noise.
* **Near Full-Duplex Conversational Flow over Half-Duplex:** Fast and accurate 2.0-second silence detection combined with proper **EOO (End of Over)** frame transmission enables seamless turn-taking without manual PTT fatigue or trailing squelch/hum—bringing a near full-duplex conversational feel to half-duplex radio.
* **Smarter Alternative to the 180s Time-Out Timer (TOT):** Replaces the traditional "stuck-PTT" safety role of the 180s TOT with automatic 2.0s silence release. During VOX operation, the 180s forced cutoff is bypassed so operators can enjoy uninterrupted ragchews.
* **Reduced Thermal Load & Power Consumption:** Eliminates dead-air continuous transmission, dramatically reducing PA heat and cooling fan noise even during 100W full-power operation.
* **Seamless UI & Failsafe Pipeline:** Toggles instantly between `XMIT` and `VOX` via right-click even while the modem is running, and automatically guarantees `TX Noise Suppression` at the pipeline level without overwriting shared user configuration files.

### Quick Start & Operation Guide
1. **Start the Modem:** Click the **Start** button on the main FreeDV window as usual (ensure RADE mode is selected).
2. **Enable FARGAN VOX:** **Right-click** on the **`XMIT`** button and check **`FARGAN VOX`** from the context menu.
   * The button label automatically changes from **`XMIT`** to **`VOX`** (standing by in RX mode).
   * *Note:* `TX Noise Suppression` is automatically enforced in the background while FARGAN VOX is active to ensure reliable silence detection.
3. **Transmit by Speaking:** Simply speak into your microphone. Once speech is detected, the **`VOX`** button turns **Red** and transmission begins automatically.
4. **Automatic Return to RX:** Stop speaking for **2.0 seconds**. FreeDV automatically sends the EOO frame, returns to RX mode cleanly, and turns off the red indicator.
5. **Emergency Stop / Manual Override:**
   * **Immediate Abort during TX:** Left-click the red **`VOX`** button at any time to immediately stop transmitting and return to RX.
   * **Return to Manual PTT:** Right-click the **`VOX`** button and uncheck **`FARGAN VOX`** to revert to standard **`XMIT`** mode (your original `TX Noise Suppression` setting is automatically restored).

---

<a name="japanese"></a>
## 日本語 (Japanese)

### 概要
本バージョンは、FreeDV の **RADE (Radio Autoencoder)** モード専用に開発された次世代音声自動送受信機能 **「FARGAN VOX」** を搭載しています。従来の単純なマイク音量レベル判定ではなく、**FARGAN ボコーダの音響特徴量（対数エネルギーおよび有音相関度）**を 10ms 単位でリアルタイム解析することで、誤動作の少ない高精度な音声検出、快適な会話テンポ、および無線機の熱負荷低減を実現しました。

### 主な特徴
* **FARGAN特徴量ベースのインテリジェントVOX:** 単なる音量ではなく FARGAN ボコーダの特徴量（対数エネルギー・有音相関度）を 10ms 単位で判定し、環境音による誤送信を抑えた高精度な音声検出を行います。
* **半二重通信でありながら、全二重通信に近い自然な会話テンポ:** 2.0秒の高速かつ正確な無音検出と正規の **EOO（End of Over）** フレーム送出により、PTT操作の意識や受信側の1秒ハム音なしでスムーズに送受が切り替わり、半二重通信でありながら電話（全二重通信）に近い自然な会話が可能です。
* **180秒TOT（タイムアウトタイマー）の課題を解消:** 従来の「PTT切り忘れ防止用180秒TOT」の役割を「無音2.0秒での自動PTT OFF」がスマートに代替します。VOX運用時は180秒タイマーの強制切断から解放されるため、長時間のラグチューやパイルアップでも時間を気にせず交信に集中できます。
* **リグの熱負荷・消費電力の劇的な低減（実運用上のDTX効果）:** 会話の合間の無音連続送信がなくなることで、100Wフルパワー運用時でも送信機のファイナル発熱と冷却ファンの騒音が大幅に抑制されます。
* **シームレスなUIとフェイルセーフ設計:** モデム稼働中でも `XMIT` ボタンの右クリックひとつで `VOX` モードへ即座に切替可能です。また、動作中はパイプラインレベルで `TX Noise Suppression` を自動保証するため、他バージョンとの設定ファイル共用や設定ミスによる送信ロックを構造的に防止します。

### かんたん操作ガイド
1. **モデムの起動:** 通常の FreeDV と同様にメイン画面の **Start** ボタンを押します（RADEモードを選択してください）。
2. **FARGAN VOX の有効化:** メイン画面の **`XMIT`** ボタンを **右クリック** し、メニューの **`FARGAN VOX`** にチェックを入れます。
   * ボタン表記が自動的に **`XMIT`** から **`VOX`** に変わります（この時点ではまだ受信待機状態です）。
   * ※正確な無音検出を保証するため、FARGAN VOX 有効中は内部パイプラインで `TX Noise Suppression` が自動的に有効化されます。
3. **発声による自動送信:** マイクに向かって話し始めると、音声を検出した瞬間に **`VOX`** ボタンが **赤色** に点灯し、自動的に送信が始まります。
4. **無音2.0秒で自動受信復帰:** 話し終えて **2.0秒間** 無音が続くと、正規の EOO フレームを送出して自動的に送信を停止し、赤色表示が消えて受信状態へ戻ります。
5. **緊急停止・マニュアルモードへの復帰:**
   * **送信中の緊急停止:** 赤く点灯している **`VOX`** ボタンを **左クリック** すると、即座に送信を中止して受信へ戻ります。
   * **マニュアルXMITへ戻す場合:** **`VOX`** ボタンを **右クリック** して **`FARGAN VOX`** のチェックを外すと、通常の **`XMIT`** ボタンに戻ります（`TX Noise Suppression` も元の設定状態に自動復元されます）。
   
### Credits & Acknowledgements (謝辞)
* **Base Software & Architecture:** Built upon [FreeDV](https://freedv.org) by David Rowe (VK5DGR), Mooneer Salem (K6AQ), and the FreeDV development team.
* **FARGAN Vocoder:** Powered by the FARGAN neural vocoder developed by Jean-Marc Valin and contributors.
* **FARGAN VOX Design & Implementation:** Conceived, designed, and field-tested by **JA5AEA**, with technical analysis, architecture review, and code implementation assistance by **Google AI**.

---

* **ベースソフトウェア:** David Rowe氏 (VK5DGR)、Mooneer Salem氏 (K6AQ) および FreeDV 開発チームによる [FreeDV](https://freedv.org) をベースに構築しています。
* **FARGAN ボコーダ:** Jean-Marc Valin氏および開発者各位によるニューラルボコーダ FARGAN の音響特徴量解析を活用しています。
* **FARGAN VOX 設計・実装:** アマチュア無線運用の知見に基づく企画・設計・実機検証を **JA5AEA** が行い、技術解析・アーキテクチャ設計および実装支援を **Google AI** とのペアプログラミングにより進めました。


# Building FreeDV GUI

This document describes how to build the FreeDV GUI program for various operating systems.  FreeDV GUI is developed on Ubuntu Linux, and then cross compiled for Windows using Fedora Linux (Fedora has great cross compiling support) and Docker.

## Further Reading

  * http://freedv.org - introduction, documentation, downloads
  * [FreeDV GUI User Manual](USER_MANUAL.md)
  * Information on third party code included in FreeDV [here](./src/3rdparty/README.md)
  * [Code signing information for FreeDV](./CODE_SIGNING.md)

## Installing prerequisites on Ubuntu Linux

  ```
  $ sudo apt install libspeexdsp-dev sox git \
  libwxgtk3.2-dev libhamlib-dev libasound2-dev libao-dev \
  libgsm1-dev libsndfile1-dev cmake module-assistant build-essential \
  autoconf automake libtool libebur128-dev libssl-dev
  $ git clone https://github.com/freedv/freedv-gui.git
  $ cd freedv-gui

  (if using pipewire/PulseAudio -- recommended and the default) 
  $ sudo apt install libpulse-dev pulseaudio-utils
  
  (if using PortAudio)
  $ sudo apt install portaudio19-dev
  ```

  (Depending on release you may need to use `libwxgtk3.0-gtk3-dev` instead of `libwxgtk3.2-dev`.)
  
## Installing prerequisites on Fedora Linux

  ```
  $ sudo dnf groupinstall "Development Tools"
  $ sudo dnf install cmake wxGTK3-devel \
    libsndfile-devel speexdsp-devel hamlib-devel alsa-lib-devel libao-devel \
    gsm-devel gcc-c++ sox autoconf automake libtool libebur128-devel openssl-devel
  $ git clone https://github.com/freedv/freedv-gui.git
  $ cd freedv-gui

  (if using pipewire/PulseAudio -- default and recommended)
  $ sudo dnf install pulseaudio-libs-devel pulseaudio-utils

  (if using PortAudio)
  $ sudo dnf install portaudio-devel
  ```

## Running FreeDV on Linux

1. Build FreeDV to make sure the correct dependencies are linked in:

   ```
   (rade-venv) $ pwd
   /home/<user>/freedv-gui
   (rade-venv) $ ./build_linux.sh
   ```

2. Execute FreeDV:

   ```
   (rade-venv) $ pwd
   /home/<user>/freedv-gui/build_linux
   (rade-venv) $ export GDK_BACKEND=x11 # optional, see (*) below
   (rade-venv) $ src/freedv
   ```

(*) If your Linux distribution and/or desktop environment uses Wayland, FreeDV will always open in the middle 
of the screen, regardless of where you positioned it before. You can avoid this by having FreeDV run as an 
X11 application instead using XWayland (`GDK_BACKEND=x11`).

Alternatively, you can use [this script](https://github.com/barjac/freedv-rade-build) developed by 
Barry Jackson G4MKT to automate the above steps. While the FreeDV project thanks him for his contribution
to helping Linux users more easily get on the air with FreeDV, the FreeDV development team will not provide 
support. All support inquiries regarding this script should be directed to the linked repo.

## Audio driver selection

By default, FreeDV uses the native audio APIs on certain platforms. These are as follows:

| Platform | Audio API |
|---|---|
| macOS | Core Audio |
| Linux | pipewire (via PulseAudio library) |
| Windows | WASAPI |

On platforms not listed above, PortAudio is used instead. PortAudio can also be explicitly selected by the
user by defining the environment variable `USE_NATIVE_AUDIO=0` before running the `build_*.sh` script
(or specifying `-DUSE_NATIVE_AUDIO=0` to `cmake`).

## Installing on Linux

You need to install the codec2 shared libraries, and freedv-gui:
  ```
  $ cd ~/freedv-gui/codec2/build_linux
  $ sudo make install
  $ cd ~/freedv-gui/build_linux
  $ sudo make install
  $ sudo ldconfig
  ```

## Radio integrations

FreeDV supports direct integration with several different types of radios. Please see [this README](./src/integrations/README.md) for
more information.
 
## Testing

The ```wav``` directory contains test files of modulated audio that you can use to test FreeDV (see the [USER_MANUAL](USER_MANUAL.md)).

## Building for Windows

Windows releases are built using the LLVM version of MinGW. This allows
one to build FreeDV for ARM as well as for Intel Windows systems.

### Prerequisites

* CMake >= 3.25.0
* Linux (tested on Ubuntu 22.04)
    * *NOTE: This does not currently work on macOS due to CMake using incorrect library suffixes.*
* NSIS for generating the installer (for example, `sudo apt install nsis` on Ubuntu)

### Instructions

1. Download LLVM MinGW at https://github.com/mstorsjo/llvm-mingw/releases/.
2. Decompress into your preferred location. For example: `tar xvf llvm-mingw-20220906-ucrt-ubuntu-18.04-x86_64.tar.xz` (The exact filename here will depend on the file downloaded in step (1). Note that for best results, you should use a build containing "ucrt" in the file name corresponding to the platform which you're building the Windows binary from.)
3. Add LLVM MinGW to your PATH: `export PATH=/path/to/llvm-mingw-20220906-ucrt-ubuntu-18.04-x86_64/bin:$PATH`. (The folder containing the LLVM tools is typically named the same as the file downloaded in step (2) minus the extension.)
4. Create a build folder inside freedv-gui: `mkdir build_windows`
5. Run CMake to configure the FreeDV build: `cd build_windows && cmake -DCMAKE_TOOLCHAIN_FILE=${PWD}/../cross-compile/freedv-mingw-llvm-[architecture].cmake ..`
   * Valid architectures are: aarch64 (64 bit ARM), x86_64 (64 bit Intel/AMD)
6. Build FreeDV as normal: `make` (You can also add `-j[num]` to the end of this command to use multiple cores and shorten the build time.)
7. Create FreeDV installer: `make package`

## Building and installing on macOS

Using MacPorts, most of the appropriate dependencies can be installed by:

```
$ sudo port install automake git libtool sox +universal cmake wget pkgconf
```

and on Homebrew:

```
$ brew install automake libtool git sox cmake wget pkgconf
```

Once the dependencies are installed, you can then run the `build_osx.sh` script inside the source tree to build
FreeDV and associated libraries (codec2, hamlib). A FreeDV.app app bundle will be created inside the build_osx/src
folder which can be copied to your system's Applications folder.

*Note: for distribution, code signing is required. The following commands can be run to enable this:*

```
CODESIGN_IDENTITY=[identity in your keychain] UNIV_BUILD=1 ./build_osx.sh
cd build_osx
make release
```

## Building with Profile Guided Optimization (PGO)

Profile Guided Optimization is an optimization strategy supported by the Clang compiler that uses profiling data
to govern optimization decisions. This can significantly improve the runtime performance of many applications, especially
with higher optimization levels. In testing with FreeDV, the AppImages are able to use up to 25% less CPU using a
combination of `BUILD_TYPE=Release`, link-time optimization (LTO) and PGO. Currently this is supported for macOS and Linux 
using the LLVM version of the Clang compiler (*not* the one Apple ships with Xcode).

To build with PGO enabled:

1. Perform an initial instrumented build using the `./build_linux.sh` (or `./build_osx.sh`) script, making sure to overide
   the relevant environment variables to use the correct version of Clang. Example below with macOS and Homebrew:

```
$ BUILD_TYPE=Release UT_ENABLE=0 BUILD_DEPS=1 PGO_INSTRUMENT=1 CC=$(brew --prefix llvm@20)/bin/clang CXX=$(brew --prefix llvm@20)/bin/clang++ OBJCXX=$(brew --prefix llvm@20)/bin/clang ./build_osx.sh 
```

2. Execute FreeDV and use normally to obtain sufficient profiling data. An automated script is available to do this:

```
cd build_osx
LLVM_PROFILE_FILE="code-%p.profraw" FREEDV_COMPUTER_TO_RADIO_DEVICE="VB-Cable" FREEDV_RADIO_TO_COMPUTER_DEVICE="VB-Cable" FREEDV_COMPUTER_TO_SPEAKER_DEVICE="BlackHole1 2ch" FREEDV_MICROPHONE_TO_COMPUTER_DEVICE="BlackHole2 2ch" ../test/generate_pgo_profiles.sh 2>&1
$(brew --prefix llvm@20)/bin/llvm-profdata merge -output $(pwd)/../code.profdata code-*.profraw
```

(`FREEDV_COMPUTER_TO_RADIO_DEVICE`, `FREEDV_RADIO_TO_COMPUTER_DEVICE`, `FREEDV_COMPUTER_TO_SPEAKER_DEVICE` and `FREEDV_MICROPHONE_TO_COMPUTER_DEVICE` are optional on Linux,
where PulseAudio/pipewire null sink(s) will be created if these are not provided).

3. Perform a final build with the collected profiling data:

```
rm -rf build_osx
BUILD_TYPE=Release UT_ENABLE=0 UNIV_BUILD=1 BUILD_DEPS=1 PGO_USE_PROFILE=$(pwd)/code.profdata CC=$(brew --prefix llvm@20)/bin/clang CXX=$(brew --prefix llvm@20)/bin/clang++ OBJCXX=$(brew --prefix llvm@20)/bin/clang  ./build_osx.sh
```

Limitations:

1. The best results are obtained if having FreeDV build all required dependencies itself (`BUILD_DEPS=1`). The optimization process 
   is unable to touch already-compiled dyanmic libraries, so performance gains will likely be less without this option.
