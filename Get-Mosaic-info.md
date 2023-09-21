### Get Mosaic info for a given Mosaic ID
* Following parameters required:
  * **MosaicID** - mosaic identifier to get info from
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
  
  std::string accountAddress = "SDHDCKRVH4NXSKIRX3M7PLPMP6F4O3Z3JUWKJHLB";

  auto client = xpx_chain_sdk::getClient(config);
  auto mosaicID = client->account()->getAccountInfo(accountAddress).mosaics[0].id;

  auto mosaicInfo = client->mosaics()->getMosaicInfo(mosaicID);
  std::cout << mosaicInfo.data.mosaicId << std::endl;
  std::cout << mosaicInfo.data.amount << std::endl;
  std::cout << mosaicInfo.data.height << std::endl;
  std::cout << mosaicInfo.data.owner << std::endl;

  auto mosaicProperties = mosaicInfo.data.properties;
  for (auto& mosaicProperty : mosaicProperties) {
    std::cout << mosaicProperty.value << std::endl;
  }

  std::cout << mosaicInfo.meta.id << std::endl;
  return 0;
}
```

### Get an array of Mosaic info of multiple Mosaics
* Following parameters required:
  * **vector\<MosaicID\>MosaicIDs** - mosaic identifiers to get info from
* Return - array of mosaic info class
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>
#include <vector>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";

  xpx_chain_sdk::MosaicId mosaicID1 = 992621222383397347;
  xpx_chain_sdk::MosaicId mosaicID2 = 2761073989369673764;

  auto client = xpx_chain_sdk::getClient(config);
  std::vector<xpx_chain_sdk::MosaicId> mosaicIDs = {mosaicID1, mosaicID2};

  auto mosaicInfos = client->mosaics()->getMosaicInfos(mosaicIDs).mosaics;
  for (auto& mosaicInfo : mosaicInfos) {
    std::cout << mosaicInfo.data.mosaicId << std::endl;
  }
  return 0;
}
```

### Get an array of Mosaic name of multiple Mosaics
* Following parameters required:
  * **vector\<MosaicID\>MosaicIDs** - mosaic identifiers to get info from
* Return - array of mosaic name class
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>
#include <vector>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  xpx_chain_sdk::MosaicId mosaicID1 = 992621222383397347;
  xpx_chain_sdk::MosaicId mosaicID2 = 2761073989369673764;

  auto client = xpx_chain_sdk::getClient(config);
  std::vector<xpx_chain_sdk::MosaicId> mosaicIDs = {mosaicID1, mosaicID2};

  auto mosaicNames = client->mosaics()->getMosaicsNames(mosaicIDs).names;
  for (auto& mosaicName : mosaicNames) {
    std::cout << mosaicName.mosaicId << std::endl;
  }
  return 0;
}
```