### Get the current height of the chain
* Return - current height of the chain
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
  std::cout << height << std::endl;
  return 0;
}
```

### Get the current score of the chain
* Return - score info class
  * Highest score
  * Lowest score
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
  auto score= client->blockchain()->getCurrentScore();
  std::cout << score.scoreHigh << std::endl;
  std::cout << score.scoreLow << std::endl;
  return 0;
}
```

### Get Storage info of the chain
* Return - storage info class
  * Number of blocks
  * Number of transactions
  * Number of accounts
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
  auto storage = client->blockchain()->getStorageInfo();
  std::cout << storage.numBlocks << std::endl;
  std::cout << storage.numTransactions << std::endl;
  std::cout << storage.numAccounts << std::endl;
  return 0;
}
```

### Get Block info for a given block height
* Following parameters required:
  * Height - height of block to get info from
* Return
  * block data
    * Signature
    * Timestamp
    * Difficulty
    * Fee multiplier
    * Previous block hash
    * Transactions hash
    * Receipts hash
    * State hash
    * Beneficiary public key
  * block meta data
    * Hash
    * Generation hash
    * Total fee
    * Number of transactions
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
  
  auto block = client->blockchain()->getBlockByHeight(height);
  std::cout << block.data.signature << std::endl;
  std::cout << block.data.timestamp << std::endl;
  std::cout << block.data.difficulty << std::endl;
  std::cout << block.data.feeMultiplier << std::endl;
  std::cout << block.data.previousBlockHash << std::endl;
  std::cout << block.data.blockTransactionsHash << std::endl;
  std::cout << block.data.blockReceiptHash << std::endl;
  std::cout << block.data.stateHash << std::endl;
  std::cout << block.data.beneficiaryPublicKey << std::endl;
  return 0;
}
```

### Get an array of Block info for a given block height and limit
* Following parameters required:
  * Height - height of block to get info from
  * Limit - how many block infos to return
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
  
  auto blocks = client->blockchain()->getBlockByHeightWithLimit(height - 1, 25).blocks;
  for (auto& block: blocks) {
    std::cout << block.data.signature << std::endl;
  }
  return 0;
}
```

### Get transactions from a block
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
  
  return 0;
}
```