Welcome to the eper wiki!

# Branch maintenance

- `upstream` ... Upstream branch to sync with massemanet/eper. This branch should be completely same as upstream.
- `develop` ... A basho-modified branch with several flavor.
- `old-basho-develop` ... A branch used until Riak 2.1 / Riak CS 2.0.

# How to catch up to upstream

When a new version of eper has been release, take following step to catch up this fork.

```sh
git fetch
git checkout upstream
git pull git://github.com/massemanet/eper master
git checkout develop
git rebase upstream
git tag 0.92-basho1
```

Or it may be better to rebase on specific release tag at upstream like 0.92.

# What's the flavor

- git wildcard in app.src
- dialyzer thingie
- chat bot notification (to be removed, as chat bot is no longer active)


# Important tags

## 0.92-basho1

The first version of new basho develop branch. This is massemanet/eper 0.92.0 + some Basho flavors.

## 0.78

The last version of `old-basho-develop` branch. This is included in Riak 2.0 and 2.1. Riak CS 1.5 and 2.0.

## Others

0.xx and 0.xx.0 (except 0.78) is all tagged at upstream repository.