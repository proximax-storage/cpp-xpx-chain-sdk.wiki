### Create Download Channel [Failure_Storage_No_Replicator]
* Following parameters required:
  * **Drive Key**
  * **Download Size**
  * **Feedback Fee**
  * **Size of Public Key List**
  * **Public Key List**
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
  xpx_chain_sdk::ParseHexStringIntoContainer("DE86F322B5D39CD579565D6D17F4FED0AA0878EC8CF8B14E873C5B1D3D10593A", 64, driveKey);
  uint64_t downloadSize = 1000;
  xpx_chain_sdk::Amount feedbackFeeAmount = 10;
  std::vector<xpx_chain_sdk::Key> listOfPublicKeys;

  for (std::array<uint8_t, 32> key : listOfPublicKeys)
  {
    xpx_chain_sdk:: Key newKey;
    xpx_chain_sdk::ParseHexStringIntoContainer("0455F5326D5C380115E4BAE4B6EB2CEF4F83C3E5C4517494BFE11F5554135CF7", 64, newKey);
    listOfPublicKeys.emplace_back(newKey);
  }

  auto createDownloadChannelTransaction = xpx_chain_sdk::CreateDownloadTransaction
  (
    driveKey,
    downloadSize,
    feedbackFeeAmount,
    listOfPublicKeys.size(),
    listOfPublicKeys,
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

  account->signTransaction(createDownloadChannelTransaction.get());
  xpx_chain_sdk::Hash256 hash = createDownloadChannelTransaction->hash();
  auto bin = createDownloadChannelTransaction->binary();
  client->transactions()->announceNewTransaction(bin);
 
  for (int i = 0; i < sizeof(hash); i++)
  {
    std::cout << ToHex(hash[i]);
  }
  std::cout << std::endl;
  return 0;
}
```