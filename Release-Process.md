* Update the version number under source/package.json
* commit source & push
* tag release: `git tag -a vx.y.z -m "vx.y.z"`
* cd source/apickli; ./generate-npm.sh
* modify the tag description in github under releases (need to login with a user with permissions to do this)