### ROS3 VFD now reads an alternate endpoint URL from the AWS configuration file

   The ROS3 VFD resolved an alternate S3 endpoint URL only from a file access
   property list or from the `AWS_ENDPOINT_URL_S3` and `AWS_ENDPOINT_URL`
   environment variables. An `endpoint_url` setting in the shared AWS configuration
   file (`~/.aws/config`) was ignored, even though the AWS CLI and the AWS SDKs
   honor it, so a configuration that worked with other AWS tooling was inactive
   under the ROS3 VFD.

   The VFD now follows the AWS specified order when parsing for the `endpoint_url`
   entry under the `s3` key of the `[services ...]` section named by the active
   profile, followed by the `endpoint_url` entry of the profile itself. A file
   access property list and the two environment variables continue to take
   precedence, in that order.

   Note that this changes where requests are sent for an application that has an
   `endpoint_url` configured in the AWS configuration file but the ROS3 VFD ignored
   it until now. Setting the `AWS_IGNORE_CONFIGURED_ENDPOINT_URLS` environment
   variable, or the `ignore_configured_endpoint_urls` entry of the active profile,
   to "true" restores the previous behavior by suppressing every endpoint source
   except the file access property list.

   Fixes GitHub issue #6739
