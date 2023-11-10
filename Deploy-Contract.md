### Deploy Contract
* Following parameters required:
  * **Drive Key**
  * **File Name**
  * **Function Name**
  * **Actual Arguments**
  * **Execution Call Payment**
  * **Download Call Payment**
  * **Service Payments**
  * **Automatic Executions File Name**
  * **Automatic Executions Function Name**
  * **Automatic Executions Call Payment**
  * **Automatic Download Call Payment**
  * **Automatic Executions Number**
  * **Assignee**
  * **Maximum Fee**
  * **Deadline**
  * **Network ID**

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

  uint64_t driveSize = 1024;
  uint64_t replicatorsCount = 5;
  xpx_chain_sdk::Amount verificationFeeAmount = 100;
  xpx_chain_sdk::NetworkIdentifier networkIdentifier = xpx_chain_sdk::NetworkIdentifier::Mijin_Test;
  auto client = xpx_chain_sdk::getClient(config);

  xpx_chain_sdk::Key driveKey;
  // GET/bcdrives
  xpx_chain_sdk::ParseHexStringIntoContainer("39C762672C55EF0DAE7365553CF235E6AB7BB41058E1DC2469E28FDCA97AA990", 64, driveKey);
  std::string fileName = "sc.wasm";
  std::string functionName = "run";
  std::vector<uint8_t> actualArguments;
  xpx_chain_sdk::Amount executionCallPayment = 1;
  xpx_chain_sdk::Amount downloadCallPayment = 0;
  xpx_chain_sdk::MosaicContainer servicePayments;
  std::string automaticExecutionsFileName = "autorun.wasm";
  std::string automaticExecutionsFunctionName = "run";
  xpx_chain_sdk::Amount automaticExecutionsCallPayment = 1;
  xpx_chain_sdk::Amount automaticDownloadCallPayment = 0;
  uint32_t automaticExecutionsNumber = 1;
  xpx_chain_sdk::Key assignee;
  xpx_chain_sdk::ParseHexStringIntoContainer("AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", 64, assignee);
  
  auto deployContractTransaction = xpx_chain_sdk::CreateDeployContractTransaction
  (
    driveKey,
    fileName,
    functionName,
    actualArguments,
    executionCallPayment,
    downloadCallPayment,
    servicePayments,
    automaticExecutionsFileName,
    automaticExecutionsFunctionName,
    automaticExecutionsCallPayment,
    automaticDownloadCallPayment,
    automaticExecutionsNumber,
    assignee,
    std::nullopt,
    std::nullopt,
    networkIdentifier
  );

  std::string privateKey = "819F72066B17FFD71B8B4142C5AEAE4B997B0882ABDF2C263B02869382BD93A0";
  auto account = std::make_shared<xpx_chain_sdk::Account>([privateKey](xpx_chain_sdk::PrivateKeySupplierReason reason, xpx_chain_sdk::PrivateKeySupplierParam param)
  {
    xpx_chain_sdk::Key key;
    ParseHexStringIntoContainer(privateKey.c_str(), privateKey.size(), key);
    return xpx_chain_sdk::PrivateKey(key.data(), key.size());
  }, networkIdentifier);

  account->signTransaction(deployContractTransaction.get());
  xpx_chain_sdk::Hash256 hash = deployContractTransaction->hash();
  auto bin = deployContractTransaction->binary();
  client->transactions()->announceNewTransaction(bin);
 
  for (int i = 0; i < sizeof(hash); i++)
  {
    std::cout << ToHex(hash[i]);
  }
  std::cout << std::endl;
  return 0;
}
```