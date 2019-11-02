This is the guide for maintainers:

## Prerequistences 

PHP & [Robo](http://robo.li) as a build manager installed. Sorry, but there npm scripts are not enough for us, and gulp and grunt are very obsolete as build managers. 

The simplest way to get robo:

```
wget http://robo.li/robo.phar
```
Use it as `php robo.phar` or copy to $PATH to you could access it globally:

```
chmod +x robo.phar && sudo mv robo.phar /usr/bin/robo
```

## Release Process

1. pull in the latest changes from master
2. create branch `release-x.x.x` and switch to it
3. update version in `package.json`
4. go through commits in this release and write a changelog. 
  * Changelog should be written not for robots! 
  * Use simple wording explaining what a change was, how to use a new feature (maybe with a code example), and mention a related issue. 
  * When using `#123` a link for issue #123 will be automatically added. 
  * A contributor must be mentioned. We use GitHub names with `@` prefix. A link to user profile is automatically added.
5. run `robo docs` to build documentation
6. commit all changes, push, and make PR
7. check that all tests pass and merge your PR
8. run `robo publish` to publish latest release. A website will be updated.
9. Post announcements in Twitter & Slack

## Updating a website

* Run `robo docs` to build docs from helpers
* Run `robo publish:site` to update a website

