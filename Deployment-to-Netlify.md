In continuous deployment settings of Netlify:

### Deploy settings

**Repository:**
https://github.com/oraclesorg/ico-wizard

**Branch:**
master

**Build command:**
git submodule update --init --recursive --remote && npm run build && cp ./build/index.html ./build/invest.html && cp ./build/index.html ./build/crowdsale.html

**Publish directory:**
build/

**Build environment variables:**
- **Key:** "REACT_APP_REGISTRY_ADDRESS"
- **Value:** {$networkID:$registryContractAddress}*

*Example: {"77":"0x058faf0b1248a6de96ef51696564fe5d64b5e231","99":"0x41D420ED515E51A4023fBa2945a46186274181d6"}