### Get Liquidity Provider info for a given public key
* Following parameters required:
  * **Key** - provider key to get info from
* Return - liquidity provider class
  * liquidity provider data
    * Mosaic ID
    * Provider key
    * Owner
    * Additionally minted
    * Slashing account
    * Slashing period
    * Window size
    * Height created
    * Alpha, Beta
    * Recent turnover
    * Array of turnover history
```cpp
#include <xpxchaincpp/sdk.h>
#include <iostream>

using namespace xpx_chain_sdk;

int main() 
{
  xpx_chain_sdk::Config config = xpx_chain_sdk::GetConfig();
  config.nodeAddress = "127.0.0.1";
  config.port = "3000";
  
  std::string key = "";

  auto client = xpx_chain_sdk::getClient(config);
  auto liquidityProvider = client->liquidityProvider()->getLiquidityProviderByKey(key).data;

  std::cout << liquidityProvider.mosaicId << std::endl;
  std::cout << liquidityProvider.providerKey << std::endl;
  std::cout << liquidityProvider.owner << std::endl;
  std::cout << liquidityProvider.additionallyMinted << std::endl;
  std::cout << liquidityProvider.slashingAccount << std::endl;
  std::cout << liquidityProvider.slashingPeriod << std::endl;
  std::cout << liquidityProvider.windowSize << std::endl;
  std::cout << liquidityProvider.creationHeight << std::endl;
  std::cout << liquidityProvider.alpha << std::endl;
  std::cout << liquidityProvider.beta << std::endl;
  std::cout << liquidityProvider.recentTurnover.rate.currencyAmount << std::endl;
  std::cout << liquidityProvider.recentTurnover.rate.mosaicAmount << std::endl;
  std::cout << liquidityProvider.recentTurnover.turnover << std::endl;

  auto turnoverHistory = liquidityProvider.turnoverHistory;
  for (auto& turnoverData : turnoverHistory) {
    std::cout << turnoverData.turnover << std::endl;
  }
  return 0;
}
```