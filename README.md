This repository hosts the source for [ravron.com](https://ravron.com). The site
is built using the static site generator [Hugo](https://gohugo.io/), and hosted
on [S3](https://aws.amazon.com/s3/) using
[CloudFront](https://aws.amazon.com/cloudfront/) as the CDN. If you find any
errors or wish to suggest improvements, pull requests are welcome.

## Local development

Install Hugo (`brew install hugo`), then:

```sh
hugo server --buildDrafts          # preview at http://localhost:1313
hugo new content posts/my-post.md  # start a new draft
hugo build --minify --panicOnWarning  # build as CI does, into public/
```

## Deployment

Pushing to `master` builds the site and deploys it with [GitHub
Actions](.github/workflows/deploy.yml). Pull requests are built but not
deployed.

CI pins its Hugo version with `HUGO_VERSION` in the workflow. To upgrade, change
it there after checking that the build passes locally on the same version.

The AWS resources, including the CloudFront functions that rewrite URLs and add
security headers, are managed with Terraform in a separate repository. The
headers under `[server]` in `hugo.toml` mimic the production ones for local
development, so keep them in step.
