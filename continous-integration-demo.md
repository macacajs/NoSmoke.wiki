# CI Demo {#setup-guide}

Based on previous information we have provided,  we have talked about how to [install](https://github.com/macacajs/NoSmoke/wiki/deploy-on-server.md), customize nosmoke testing via [hooks](https://github.com/macacajs/NoSmoke/wiki/hook-templates.md) and [configuration](https://github.com/macacajs/NoSmoke/wiki/configuration-parameters.md) files and nosmoke [command line tools](https://github.com/macacajs/NoSmoke/wiki/setup.md). Here is the last step in the series of documents, where you can see how a living CI instance of NoSmoke is scripted.

#### 1.Example:

```bash
source ~/.zshrc

echo "#0 clean server process"
lsof -P | grep ':3554' | awk '{print $2}' | xargs kill -9
lsof -P | grep ':3564' | awk '{print $2}' | xargs kill -9

sleep 5

echo "#1 initiate macaca server"

macaca server --verbose -p 3554 &

sleep 5

echo "#2 initiate nosmoke"

nosmoke -s -c /Users/jenkins/chenghuai/hkwalletnosmoke/HK-Wallet-Config/crawler.config-android.yml \
        -h /Users/jenkins/chenghuai/hkwalletnosmoke/HK-Wallet-Config/hooks-android.js \
        --server http://localhost:3554 \
        -p 3564

```

After this is executed, the report file will be generated at the dir where the script has been executed.

![](https://raw.githubusercontent.com/wiki/macacajs/NoSmoke/assets/generated_output.png)
