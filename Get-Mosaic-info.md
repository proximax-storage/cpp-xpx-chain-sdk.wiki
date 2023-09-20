### Get Mosaic info
* Following parameters required:
  * **MosaicID** - mosaic identifier
* Return - mosaic info class
  * mosaic data
    * Mosaic ID
    * Amount
    * Height
    * Owner
    * Array of Mosaic properties
  * mosaic meta data
    * ID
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
  auto networkConfig = client->mosaics()->getMosaicInfo()
  std::cout << networkConfig.data.height << std::endl;
  std::cout << networkConfig.data.config << std::endl;
  std::cout << networkConfig.data.supportedEntityVersions << std::endl;
  return 0;
}
```