# Add drive
### Set verification fee
```cpp
#include <cpp-xpx-chain-sdk/include/xpxchaincpp/types.h>

int main() 
{
  xpx_chain_sdk::Amount verificationFee = 100;
  return 0;
}
```

### Set blockchain network identifier
* Network ID:
  * Zero = 0
  * Mijin = 0x60
  * Mijin_Test = 0x90
  * Private = 0xC8
  * Private_Test = 0xB0
  * Public = 0xB8
  * Public_Test = 0xA8
```cpp
#include <cpp-xpx-chain-sdk/include/xpxchaincpp/types.h>

int main() 
{
  xpx_chain_sdk::NetworkIdentifier networkID = xpx_chain_sdk::NetworkIdentifier::Mijin_Test;
  return 0;
}
```

### Create drive preparation transaction
* first param - Size of drive
* second param - Verification fee
* third param - Number of replicators
* fourth param - Maximum fee
* fifth param - Deadline
* sixth param - Network Identifier
```cpp
#include <xpx_chain_sdk/sdk.h>
#include <iostream>

using namespace xpx_chain_sdk;

int main() 
{
  uint64_t driveSize = 1024; //MB
  uint16_t replicatorsCount = 5;
  xpx_chain_sdk::Amount verificationFeeAmount = 100;
  xpx_chain_sdk::NetworkIdentifier networkIdentifier = xpx_chain_sdk::NetworkIdentifier::MijinTest;

  auto prepareDriveTransaction = xpx_chain_sdk::CreatePrepareBcDriveTransaction(driveSize, 
                                                                                verificationFeeAmount, 
                                                                                replicatorsCount, 
                                                                                std::nullopt, 
                                                                                std::nullopt, 
                                                                                networkIdentifier);
  std::cout << "Successfully created a drive preparation transaction" << std::endl;
  return 0;
}
```

### Sign transaction
```cpp
// How to create account?
```