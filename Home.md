# L1nkr - Simple LinkTree Hugo Theme

<p align="center">
  <img src="https://raw.githubusercontent.com/chrede88/l1nkr/main/images/screenshot.png" alt="L1nkr - Simple LinkTree Hugo Theme">
</p>

## Installation
Although you can edit your site directly on Github, it's recommended to clone your repo to your local computer and edit locally. You'll need both Go and Hugo installed on your local machine. You can find out how to install both by following these two links:

[Go](https://go.dev/doc/install)<br>
[Hugo](https://gohugo.io/installation/)

Once you've both Go and Hugo installed head over to the [template](https://github.com/chrede88/L1nkrTemplate?tab=readme-ov-file#installation) which is the easiest way to start using the L1nkr theme.

---

## Site Configuration
Follow the link to the [configuration](./Configuration) section.

---

## Update
The theme version used to build the site is defined in `go.mod` file.

The best practice is to update to released and tested versions. To update to a specific version execute the following command in a terminal/commandline (at the root path of your site repo):

```shell
  hugo mod get github.com/chrede88/L1nkr@vX.Y.Z
```
Replace X,Y & Z with the corresponding version numbers. You can find the releases [here](https://github.com/chrede88/L1nkr/releases). Please check if any breaking changes are listed under the release you want to update to, before proceeding.

---

## Deploy to Github Pages

You can easily deploy your site to Github Pages. This is a great way to deploy a small static site and the best: It's Free :+1:. More info can be found [here](./Deploy)