### Get Network Config on current block height
* Return - network config data class
  * Height
  * Config
  * Supported entity versions
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  auto client = xpx_chain_sdk::getClient(config);
  auto networkConfig = client->network()->getNetworkConfig();
  std::cout << networkConfig.data.height << std::endl;
  std::cout << networkConfig.data.config << std::endl;
  std::cout << networkConfig.data.supportedEntityVersions << std::endl;
  return 0;
}
```

### Get Network Config for a given block height
* Following parameters required:
  * **Height** - height of block to get info from
* Return - network config data class
  * Height
  * Config
  * Supported entity versions
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  auto client = xpx_chain_sdk::getClient(config);
  auto height = client->blockchain()->getBlockchainHeight();

  auto networkConfig = client->network()->getNetworkConfigAtHeight(height);
  std::cout << networkConfig.data.height << std::endl;
  std::cout << networkConfig.data.config << std::endl;
  std::cout << networkConfig.data.supportedEntityVersions << std::endl;
  return 0;
}
```

### Get Network info
* Return - network info class
  * Name
  * Description
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  auto client = xpx_chain_sdk::getClient(config);
  auto info = client->network()->getNetworkInfo();
  std::cout << info.name << std::endl;
  std::cout << info.description << std::endl;
  return 0;
}
```

### Get Network version on current block height
* Return - network version data class
  * Height
  * Version
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  auto client = xpx_chain_sdk::getClient(config);
  auto version = client->network()->getNetworkVersion();
  std::cout << version.data.height << std::endl;
  std::cout << version.data.version << std::endl;
  return 0;
}
```

### Get Network version for a given block height
* Following parameters required:
  * **Height** - height of block to get info from
* Return - network version data class
  * Height
  * Version
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  auto client = xpx_chain_sdk::getClient(config);
  auto height = client->blockchain()->getBlockchainHeight();

  auto version = client->network()->getNetworkVersionAtHeight(height);
  std::cout << version.data.height << std::endl;
  std::cout << version.data.version << std::endl;
  return 0;
}
```