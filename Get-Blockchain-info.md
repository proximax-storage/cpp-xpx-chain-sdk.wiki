### Get the current height of the chain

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
  std::string publicKey = "E92978122F00698856910664C480E8F3C2FDF0A733F42970FBD58A5145BD6F21";
  std::string privateKey = "7AA907C3D80B3815BE4B4E1470DEEE8BB83BFEB330B9A82197603D09BA947230";

  auto client = xpx_chain_sdk::getClient(config);
  auto height = client->blockchain()->getBlockchainHeight();
  std::cout << height << std::endl;
  return 0;
}
```