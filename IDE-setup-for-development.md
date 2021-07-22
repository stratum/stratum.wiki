The Stratum project does not enforce the use of a specific IDE/Editor. But the team suggest using the following IDEs:

1. CLion
2. Visual Studio Code

CLion
----

The CLion IDE provides full support of Bazel build toolchain. This IDE requires additional setup for Bazel.

#### Install the Bazel plugin

To install Bazel support for CLion IDE, got to **Preferences/Plugins** and choose **Browse repositories**. Search **Bazel** and install the plugin.

Note that the latest version of CLion might not support Bazel plugin. Please find the version which supports the plugin from [this page](https://plugins.jetbrains.com/plugin/8609-bazel).

After plugin installed and restart, go to **Preferences/Bazel Settings** to set up the Bazel binary path.

#### Import the Stratum project

To import the Stratum code to the CLion IDE:

 - Choose **Import Bazel Project** from the welcome window.
 - Set up the path of the Stratum workspace.
 - Choose **Create from scratch**.
 - Click **Finish** to import.
   - No need to modify the project view setting

After import, the IDE will start analyzing the project. This might takes about five minutes.

> It is normal that non-Linux system (e.g., OSX) cannot resolve some Linux headers (e.g., epoll.h, inotify.h).

Visual Studio Code
----

The Visual Studio Code does not fully support importing Bazel project. But it still an excellent and light-weight tool to develop the Stratum project.

The Visual Studio Code IDE requires additional settings which allow the IDE searching generated header files (compiled protobuf, external code, ...).

#### Import the Stratum project

To import the stratum project, click **File/Open...** and choose the Stratum folder.

#### Setup IDE (Optional)

The IDE requires optional configuration for auto-complete, code navigation, coding style, test coverage, and so on.

To add config for Stratum project, create a JSON file `settings.json` under `.vscode` directory and put the following:

```json
{
    "editor.tabSize": 2,
    "editor.rulers": [
        80
    ],
    "C_Cpp.default.cStandard": "c11",
    "C_Cpp.default.cppStandard": "c++11",
    "C_Cpp.default.includePath": [
        "${workspaceFolder}/**",
        "${workspaceFolder}/bazel-genfiles/stratum/**",
        "${workspaceFolder}/bazel-genfiles/external/*/**"
    ],
    "C_Cpp.default.intelliSenseMode": "clang-x64",
    "coverage-gutters.coverageFileNames": [
        "_coverage_report.dat"
    ],
    "coverage-gutters.coverageBaseDir": "bazel-out/_coverage"
}
```

Debugging a target (WIP)
----

To enable debugging, pass `--compilation_mode=dbg` to Bazel when building a target.

The target will be built with symbols for debugging. And be able to run with tools like `gdb`

_TODO: Support debugging by CLion and VSCode_