# Get an AWS account
* [Get an AWS account](https://aws.amazon.com/?nc1=h_ls) -> From the best "Sign in to the Console" button.
	* When considering using AWS, you can use the AWS free tier.
		* [AWS Free Tier](https://aws.amazon.com/free/?nc1=h_ls&all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc)

# Log in to the AWS Management Console
* [Amazon Web Services](https://aws.amazon.com/?nc1=h_ls) -> My Account -> AWS Management Console

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_login_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_login_en.png" width="480px" target="_blank"></a>

# Move to IoT Core Control Panel
* AWS services -> All services -> IoT Core

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_all_services_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_all_services_en.png" width="480px" target="_blank"></a>

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_iot_core_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_iot_core_en.png" width="480px" target="_blank"></a>

# Create a security policy

* Secure -> Policies -> Create a policy

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy_en.png" width="480px" target="_blank"></a>

* Enter the name (arbitrary character string) -> Advanced mode

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy2_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy2_en.png" width="480px" target="_blank"></a>

* Copy the code below

```
{
	"Version": "2012-10-17",
	"Statement":
	[
		{
			"Effect": "Allow",
			"Action": "iot:Connect",
			"Resource": "*"
		},
		{
			"Effect": "Allow",
			"Action": "iot:Publish",
			"Resource": "*"
		},
		{
			"Effect": "Allow",
			"Action": "iot:Subscribe",
			"Resource": "*"
		},
		{
			"Effect": "Allow",
			"Action": "iot:Receive",
			"Resource": "*"
		}
	]
}
```

* Paste the copied code into the policy syntax -> Create

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy3_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy3_en.png" width="480px" target="_blank"></a>

# Register your device (thing) with AWS IoT

* Manage -> Things -> Register a thing

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things_en.png" width="480px" target="_blank"></a>

* Creating AWS IoT things -> Create a single thing

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things2_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things2_en.png" width="480px" target="_blank"></a>

* Add your device to the thing registry -> Name (arbitrary name) -> Next
* Make a note of the name with a text editor (will be used later)

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things3_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things3_en.png" width="480px" target="_blank"></a>

* Add a certificate for your thing -> Create certificate -> Download **A certificate for this thing/A public key/A private key**

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things4_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things4_en.png" width="480px" target="_blank"></a>

* Be sure to download **A certificate for this thing/A public key/A private key** here
* Push the **Activate** button

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things5_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things5_en.png" width="480px" target="_blank"></a>

* Add a policy for your thing

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things6_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things6_en.png" width="480px" target="_blank"></a>

# Check AWS IoT endpoints

* Make a note of the endpoint in a text editor etc. (will be used later)

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_confirm_custom_endpoint_en.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_confirm_custom_endpoint_en.png" width="480px" target="_blank"></a>


