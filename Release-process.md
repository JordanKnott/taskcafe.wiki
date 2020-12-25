```
git tag -s $VERSION -m 'v$VERSION'
git push origin master --tags
docker build . -t taskcafe/taskcafe:latest -t taskcafe/taskcafe:$VERSION
docker push taskcafe/taskcafe:latest
docker push taskcafe/taskcafe:$VERSION
```