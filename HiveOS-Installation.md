As of right now, Avermore is not yet on HiveOS. However, you can replace my old `sgminer-brian112358-x16r-v0.4.0` miner with the new (and improved) Avermore with the following commands:

```
wget https://github.com/brian112358/avermore-miner/releases/download/v1.1/avermore-v1.1-linux.zip
unzip avermore-v1.1-linux.zip
cp avermore-linux/sgminer /hive/sgminer/x16r/avermore-1.1
rm /hive/sgminer/x16r/sgminer
ln -s /hive/sgminer/x16r/avermore-1.1 /hive/sgminer/x16r/sgminer
cp -R avermore-linux/kernel /hive/sgminer/x16r
```

If this works, you can clean up the temporary files:
```
rm -r avermore-linux
rm avermore-v1.1-linux.zip
```