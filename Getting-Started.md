### Prerequisites

Ensure you have the following installed:

- **C++17** or higher
- **Vulkan SDK** from https://www.lunarg.com/vulkan-sdk/
- **OpenAL SDK** from https://www.openal.org/downloads/
- **CMake** or **Premake** for build configuration

### Building the Engine

Follow these steps to build the engine:

1. Clone the repository:
   ```bash
   git clone https://github.com/WiSie98/SpriteSparkEngine.git

2. Navigate to the project directory:
   ```bash
   cd SpriteSparkEngine\Scripts

3. Generate project files:
   
   You can configure the Premake project by either using the provided batch files (Setup-Linux.sh, Setup-MacOS.sh, Setup-Windows.bat) or by manually running the following command:
   ```bash
   premake5 gmake  # for makefiles
   premake5 vs2022 # for a Visual Studio 2022 solution
   premake --help  # to see a list of supported toolsets
