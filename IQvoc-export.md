The export from the terms present in iQvoc requires (currently) some manual work.
It is necessary to enter as root the docker image where iQvoc is running with the command:

```bash
docker exec -u 0 -it bf3ea067e444 bash
```

Once entered the virtual machine, it is necessary to use the command 
```bash
rake iqvoc:export TYPE=ttl NAMESPACE='https://resources.swissartresearch.net/vocab/arch/'
```
to export a turtle version of the vocabulary. If the process succeeds, the file will be created in the folder 'iqvoc/public/export' .

To push the created file to the corresponding git repository use the commands:
```bash
git pull https://github.com/swiss-art-research-net/vocab.git master
cp ../public/export/iqvoc_dump-2019-11-12_10-30.ttl arch/architecture.ttl
sed 's/Admin Istrator/Matteo Lorenzini/g' arch/architecture.ttl
git add arch/architecture.ttl
git commit -m "update arch"
git push origin master
```