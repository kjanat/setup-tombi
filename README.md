# setup-tombi

Sets up [Tombi](https://github.com/tombi-toml/tombi) with `npm i -g`.

```yaml
- uses: kjanat/setup-tombi@master
```

Pin a commit. `master` moves.

## Version

`version` is an npm spec. Empty means `latest`.

```yaml
- uses: kjanat/setup-tombi@master
  with: { version: "1.0.0" }
```

## `.tool-versions`

Used when `version` is empty. Default path is `.tool-versions`. The first `tombi <version>` line wins.

```yaml
- uses: kjanat/setup-tombi@master
  with: { version-file: ".tool-versions" }
```

## Output

`version` is the installed Tombi version. `cache-hit` is `false`.
