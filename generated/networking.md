<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "my_networking" {
  source = "s3::https://test-tf-modules-versioning.s3.eu-west-1.amazonaws.com/networking-0.2.0.zip"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 0.2.0 (2022-06-01)
* PR [#13](https://github.com/giacomoaluigi/terraform-modules-demo/pull/13) - fix relative tgbindings yaml relative path

```
main.tf - change yaml relative path
```

## 0.1.0 (2022-05-30)
* PR [#7](https://github.com/giacomoaluigi/terraform-modules-demo/pull/7) - networking module

```
add networking module
```