# PBS TF ECS Service Module

## Installation

### Using the Repo Source

```hcl
github.com/pbs/terraform-aws-ecs-service-module?ref=12.0.9
```

### Alternative Installation Methods

More information can be found on these install methods and more in [the documentation here](./docs/general/install).

## Usage

This module provisions a basic ECS service. Provide the `image_repo` and `image_tag` corresponding to the Docker image you would like to run, and everything from the ECS task definition to the DNS for the load balancer will be provisioned so that you can access your application.

To make the service provisioned here private, set `lb_scheme` to `"internal"`. This will create an internal load balancer in private subnets. By default, ECS tasks are placed in private subnets regardless of `lb_scheme`. Use `task_subnet_scheme = "public"` to place tasks in public subnets (only respected when `lb_scheme = "public"`).

To switch the kind of load balancer used from an application load balancer to a network load balancer, set `load_balancer_type` to `network`.

To run an ECS service on ARM architecture, set `runtime_platform` accordingly. The `cpu_architecture` object property being set to `ARM64` is what adjusts the task definition such that the tasks run on Graviton hardware for Fargate tasks.

Integrate this module like so:

```hcl
module "service" {
  source = "github.com/pbs/terraform-aws-ecs-service-module?ref=12.0.9"

  # Required
  hosted_zone = "example.com"

  # Tagging Parameters
  organization = var.organization
  environment  = var.environment
  product      = var.product
  repo         = var.repo

  # Optional
  image_repo = "nginx"
  image_tag = "latest"
}
```

### ECS Cluster

This module will create an ECS cluster if one is not provided. If you would like to use an existing ECS cluster, provide the `cluster` variable.

```hcl
module "service" {
  source = "github.com/pbs/terraform-aws-ecs-service-module?ref=12.0.9"

  # Required
  hosted_zone = "example.com"

  # Tagging Parameters
  organization = var.organization
  environment  = var.environment
  product      = var.product
  repo         = var.repo

  # Optional
  cluster = "main"
}
```

> :warning: It is not advised to use the default of the automatically created cluster from this module in production, as collocation of services on the same cluster can lead to improved resource utilization, cost savings, reduced complexity and nicer CloudWatch dashboards.
> How much of this applies to you is dependent on your cluster configuration and use-case, however.
> Feel free to use the cluster provisioned by this module when starting out to reduce the friction of getting started, but consider moving to a dedicated cluster as soon as convenient.

### Capacity Provider Strategy (FARGATE / FARGATE\_SPOT)

By default the service runs on the `launch_type` given (`FARGATE` unless overridden). To split a service across both `FARGATE` and `FARGATE_SPOT` instead, set `fargate_weight` and/or `fargate_spot_weight` — this switches the service to a `capacity_provider_strategy` and `launch_type` is ignored.

```hcl
module "service" {
  source = "github.com/pbs/terraform-aws-ecs-service-module?ref=12.0.9"

  # Required
  hosted_zone = "example.com"

  # Tagging Parameters
  organization = var.organization
  environment  = var.environment
  product      = var.product
  repo         = var.repo

  # Optional
  fargate_weight      = 1
  fargate_spot_weight = 3
}
```

The weights above place roughly 1 in 4 tasks on `FARGATE` and the rest on `FARGATE_SPOT`. Either weight may be omitted (or set to `0`) to run entirely on the other capacity provider while still going through `capacity_provider_strategy` rather than `launch_type` — this is the only way to run a service entirely on `FARGATE_SPOT`, since `launch_type` has no Spot value.

`fargate_base` and `fargate_spot_base` set the minimum number of tasks to place on each provider before weights are applied, and both default to `0` if not set. AWS only allows a non-zero base on one capacity provider in the strategy at a time.

FARGATE and FARGATE\_SPOT must be associated with a cluster before a service can reference them. When this module creates the cluster (`cluster = null`) and it is not `cluster_ec2_backed`, that association is handled automatically. If you provide your own `cluster`, make sure FARGATE and FARGATE\_SPOT are already associated with it. Combining `cluster_ec2_backed = true` with `fargate_weight`/`fargate_spot_weight` on a module-managed cluster is not currently supported and fails a precondition check, because the EC2-backed cluster already manages its own capacity provider association for its ASG.

### Security Groups

This module creates a security group for the service's tasks, and another for the load balancer when it creates one. Each service therefore has its own security group rather than sharing one, which keeps the grant to a database or cache scoped to the single service that needs it.

Grant a service access to a resource by adding a rule to *that resource's* security group, sourced from this module's `service_sg` output — see [the sgs example](/examples/sgs).

Both security groups are named with a prefix by default, letting AWS append a unique suffix. Set `use_sg_name_prefix = false` to give them exact names via `load_balancer_sg_name` and `service_sg_name`. That is what allows security groups that already exist under a fixed name to be adopted by this module, since a security group cannot switch between a generated and a fixed name without being replaced.

### Listeners

For an ALB, the HTTPS listener rejects requests by default and forwards only those matched by a listener rule. What happens on the HTTP listener depends on `http_listener_action`:

| `http_listener_action` | HTTP listener behaviour |
|---|---|
| `null` (default) | Redirects to HTTPS, or forwards to the target group when `http_redirect = false`. With no HTTPS listener, rejects by default and serves traffic through listener rules. |
| `redirect` | Redirects to HTTPS. |
| `forward` | Forwards to the target group. |
| `fixed_response` | Rejects by default and serves traffic through listener rules, even when an HTTPS listener also exists. |

`listener_default_status_code` sets what the rejecting default action returns on both listeners (`403` by default).

Listener rules match the service's aliases on the host header, plus any `custom_http_headers`. Set `listener_rule_host_header = false` to match on the custom headers alone — for a service reachable only through a CDN that injects a shared secret header, say, where the host header varies. One rule is then created per listener instead of one per alias, and `custom_http_headers` must be non-empty because an ALB listener rule needs at least one condition.

See [the cdn-only example](/examples/cdn-only) for a service that rejects on both listeners and routes on a CDN header alone.

### SQS Scaling

With `scaling_approach = "sqs"`, the service scales on an SQS queue's metrics. The scale-up and scale-down alarms are configured independently, because a queue-backed worker usually needs asymmetric signals: scale up as soon as work arrives, but scale down only once nothing is still in flight.

`sqs_metric_name` sets the metric for both alarms. Override either side with `sqs_up_metric_name` / `sqs_down_metric_name`, and tune each alarm with the matching `sqs_up_*` / `sqs_down_*` variable for statistic, comparison operator, evaluation periods, datapoints to alarm and treat missing data. SQS can stop publishing metrics for a queue that has been idle for hours; set `sqs_down_treat_missing_data = "breaching"` so that an idle worker can still scale down.

A worker that must not be scaled down while messages are in flight, for instance, scales up on `ApproximateNumberOfMessagesVisible` and down on `ApproximateNumberOfMessagesNotVisible`:

```hcl
scaling_approach = "sqs"
sqs_queue_name   = "my-app-work"

sqs_up_metric_name         = "ApproximateNumberOfMessagesVisible"
sqs_visible_up_threshold   = 100
sqs_up_evaluation_periods  = 2
sqs_up_datapoints_to_alarm = 2

sqs_down_metric_name         = "ApproximateNumberOfMessagesNotVisible"
sqs_visible_down_threshold   = 5
sqs_down_evaluation_periods  = 2
sqs_down_datapoints_to_alarm = 2
```

### Request Count Scaling

With `scaling_approach = "request_count"`, the service scales on ALB request metrics through step scaling: a high alarm at `alb_scale_up_threshold` and a low alarm at `alb_scale_down_threshold`.

`RequestCountPerTarget` divides requests by the number of healthy tasks, so it drops whenever tasks are added or come up healthy. Set `alb_metric_name = "RequestCount"` to alarm on the target group's total requests instead, which does not depend on the number of healthy tasks, and size both thresholds as totals per `scaling_evaluation_period`. Adding tasks does not lower `RequestCount`. While traffic stays above `alb_scale_up_threshold`, the service keeps adding tasks every `scale_up_cooldown` until it reaches `max_capacity`, and it scales down only once traffic falls below `alb_scale_down_threshold`.

Tune each alarm with `alb_up_datapoints_to_alarm` / `alb_down_datapoints_to_alarm` (out of `scaling_evaluation_periods`) and `alb_up_treat_missing_data` / `alb_down_treat_missing_data`. An ALB publishes no request metrics for a period with no requests. Set `alb_down_treat_missing_data = "breaching"` so that an idle service can still scale down:

```hcl
alb_metric_name              = "RequestCount"
alb_scale_up_threshold       = 6000
alb_scale_down_threshold     = 1500
scaling_evaluation_periods   = 3
alb_up_datapoints_to_alarm   = 1
alb_down_datapoints_to_alarm = 3
alb_down_treat_missing_data  = "breaching"
```

### Step Scaling Options

The step-scaling approaches, `step_scaling` (CPU/memory), `sqs` and `request_count`, share the scale-up inputs below. They are not supported with `requests_count_scaling = true`; use `scaling_approach = "request_count"` instead.

By default every scale-up adds `scale_up_adjustment` tasks, however large the breach. Set `scale_up_steps` to add more tasks for a bigger breach. Bounds are offsets from the threshold in the metric's own units, not percentages: percentage points of CPU or memory for `step_scaling`, messages for `sqs`, and requests for `request_count`. Steps must start at `0`, be contiguous, and leave `upper_bound` unset on the last one. With `request_count` and the default threshold of 140, this adds 1 task up to 50% over the threshold, 2 tasks up to 100% over, and 4 tasks beyond that:

```hcl
scaling_approach       = "request_count"
alb_scale_up_threshold = 140

scale_up_steps = [
  { lower_bound = 0, upper_bound = 70, adjustment = 1 },
  { lower_bound = 70, upper_bound = 140, adjustment = 2 },
  { lower_bound = 140, adjustment = 4 },
]
```

Size adjustments to the service's normal task count: a step that doubles a 2-task service is a modest jump for a 20-task one. However large a step is, the service never grows beyond `max_capacity`.

A service's own metrics only rise once traffic reaches it. To scale up earlier, for instance when an upstream service starts receiving more traffic, add alarms with `additional_scale_up_alarms`. Each one triggers the same scale-up policy as the approach's own scale-up alarms. Any alarm firing scales the service up, so extra alarms can make it scale up earlier but never later. Each alarm takes CloudWatch `metric_queries`, metrics or math expressions, and exactly one of them must set `return_data = true`:

```hcl
additional_scale_up_alarms = [{
  name                = "upstream"
  threshold           = 5000
  evaluation_periods  = 2
  datapoints_to_alarm = 1
  metric_queries = [{
    id          = "upstream_requests"
    return_data = true
    metric = {
      namespace   = "AWS/ApplicationELB"
      metric_name = "RequestCount"
      dimensions = {
        LoadBalancer = "app/upstream-alb/1111111111111111"
        TargetGroup  = "targetgroup/upstream-tg/2222222222222222"
      }
    }
  }]
}]
```

Extra alarms only trigger scale-up; they do not hold back scale-down. During an upstream surge that has not yet reached this service, the service's own metric is still low, and scaling up early lowers it further, so the scale-down alarm can be in ALARM at the same time as the extra alarm. The service then scales up every `scale_up_cooldown` and back down every `scale_down_cooldown` for as long as both alarms fire. To avoid that, make scale-down deliberately slow when using extra alarms: a conservative scale-down threshold, scale-down datapoints to alarm equal to the evaluation periods, and a `scale_down_cooldown` longer than the time the surge takes to reach this service.

### Alarm Tuning Options

The `step_scaling` CPU and memory alarms take `cpu_memory_up_datapoints_to_alarm` / `cpu_memory_down_datapoints_to_alarm` (out of `scaling_evaluation_periods`; all of them when unset) and `cpu_memory_up_treat_missing_data` / `cpu_memory_down_treat_missing_data`. Each `custom_metric_step_scaling` entry takes `datapoints_to_alarm` in its `scale_up` and `scale_down` objects.

## Adding This Version of the Module

If this repo is added as a subtree, then the version of the module should be close to the version shown here:

`12.0.9`

Note, however that subtrees can be altered as desired within repositories.

Further documentation on usage can be found [here](./docs).

Below is automatically generated documentation on this Terraform module using [terraform-docs][terraform-docs]

---

[terraform-docs]: https://github.com/terraform-docs/terraform-docs

## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.13.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.0.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | 6.74.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_cluster"></a> [cluster](#module\_cluster) | github.com/pbs-common/terraform-aws-ecs-cluster-module | 2.0.0 |
| <a name="module_task"></a> [task](#module\_task) | github.com/pbs-common/terraform-aws-ecs-task-definition-module | 3.0.2 |

## Resources

| Name | Type |
|------|------|
| [aws_appautoscaling_policy.cpu_autoscaling_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.custom_metric_scale_down_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.custom_metric_scale_up_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.custom_metric_target_tracking_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.memory_autoscaling_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.request_count_scale_down_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.request_count_scale_up_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.requests_count_autoscaling_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.requests_count_scale_down_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.requests_count_scale_up_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.scale_down_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.scale_up_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.sqs_scale_down_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_policy.sqs_scale_up_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_target.autoscaling_target](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_target) | resource |
| [aws_cloudwatch_metric_alarm.additional_scale_up](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.cpu_high](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.cpu_low](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.custom_metric_high](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.custom_metric_low](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.memory_high](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.memory_low](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.request_count_high](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.request_count_low](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.requests_count_high](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.requests_count_low](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.sqs_high](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_cloudwatch_metric_alarm.sqs_low](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) | resource |
| [aws_ecs_cluster_capacity_providers.fargate_capacity_providers](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_cluster_capacity_providers) | resource |
| [aws_ecs_service.service](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_service) | resource |
| [aws_eip.nlb](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eip) | resource |
| [aws_lb.lb](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb) | resource |
| [aws_lb_listener.http](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) | resource |
| [aws_lb_listener.http_forward](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) | resource |
| [aws_lb_listener.http_redirect](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) | resource |
| [aws_lb_listener.https](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) | resource |
| [aws_lb_listener.nlb](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) | resource |
| [aws_lb_listener.nlb_tcp](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) | resource |
| [aws_lb_listener_certificate.https_extra](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener_certificate) | resource |
| [aws_lb_listener_certificate.nlb_extra](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener_certificate) | resource |
| [aws_lb_listener_rule.extra_http_redirect](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener_rule) | resource |
| [aws_lb_listener_rule.extra_https_redirect](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener_rule) | resource |
| [aws_lb_listener_rule.http_application_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener_rule) | resource |
| [aws_lb_listener_rule.https_application_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener_rule) | resource |
| [aws_lb_target_group.target_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_target_group) | resource |
| [aws_route53_record.app](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_record) | resource |
| [aws_security_group.lb_sg](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |
| [aws_security_group.service_sg](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |
| [aws_security_group_rule.lb_egress](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.lb_to_service](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.nlb_service_access_cidr](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.nlb_service_access_sg](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.service_egress](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.user_to_lb_http_cidrs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.user_to_lb_http_sgs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.user_to_lb_https_cidrs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.user_to_lb_https_sgs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.user_to_nlb_cidrs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.user_to_nlb_sgs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.user_to_virtual_node_access_cidr](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_security_group_rule.user_to_virtual_node_access_sg](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | resource |
| [aws_service_discovery_service.service](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/service_discovery_service) | resource |
| [aws_acm_certificate.primary_acm_wildcard_cert](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/acm_certificate) | data source |
| [aws_default_tags.common_tags](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/default_tags) | data source |
| [aws_route53_zone.hosted_zone](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/route53_zone) | data source |
| [aws_subnets.private_subnets](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/subnets) | data source |
| [aws_subnets.public_subnets](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/subnets) | data source |
| [aws_vpc.vpc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/vpc) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Environment (sharedtools, dev, staging, qa, prod) | `string` | n/a | yes |
| <a name="input_organization"></a> [organization](#input\_organization) | Organization using this module. Used to prefix tags so that they are easily identified as being from your organization | `string` | n/a | yes |
| <a name="input_owner"></a> [owner](#input\_owner) | Tag used to group resources according to product | `string` | n/a | yes |
| <a name="input_product"></a> [product](#input\_product) | Tag used to group resources according to product | `string` | n/a | yes |
| <a name="input_repo"></a> [repo](#input\_repo) | Tag used to point to the repo using this module | `string` | n/a | yes |
| <a name="input_acm_arn"></a> [acm\_arn](#input\_acm\_arn) | ARN of the ACM certificate to use for the service. If null, one will be guessed based on the primary hosted zone of the service. | `string` | `null` | no |
| <a name="input_additional_scale_up_alarms"></a> [additional\_scale\_up\_alarms](#input\_additional\_scale\_up\_alarms) | (optional) Extra CloudWatch alarms that trigger the scale-up policy of `scaling_approach` `step_scaling` (CPU/memory), `sqs` or `request_count`, alongside that approach's own scale-up alarms. Any one of them firing scales the service up, so they can make it scale up earlier but never later. Each alarm fires when the one `metric_queries` entry with `return_data = true` is at or above `threshold`, and is named `<name>-<alarm name>-scale-up`. Not supported with `requests_count_scaling = true`. | <pre>list(object({<br/>    name                = string<br/>    threshold           = number<br/>    evaluation_periods  = optional(number, 1)<br/>    datapoints_to_alarm = optional(number)<br/>    treat_missing_data  = optional(string, "missing")<br/>    metric_queries = list(object({<br/>      id          = string<br/>      expression  = optional(string)<br/>      label       = optional(string)<br/>      return_data = optional(bool, false)<br/>      metric = optional(object({<br/>        namespace   = string<br/>        metric_name = string<br/>        period      = optional(number, 60)<br/>        stat        = optional(string, "Sum")<br/>        unit        = optional(string)<br/>        dimensions  = optional(map(string), {})<br/>      }))<br/>    }))<br/>  }))</pre> | `[]` | no |
| <a name="input_alb_alarm_high_name"></a> [alb\_alarm\_high\_name](#input\_alb\_alarm\_high\_name) | Override name for the ALB scale-up CloudWatch alarm. Defaults to `${local.name}-request-count-high`. | `string` | `null` | no |
| <a name="input_alb_alarm_low_name"></a> [alb\_alarm\_low\_name](#input\_alb\_alarm\_low\_name) | Override name for the ALB scale-down CloudWatch alarm. Defaults to `${local.name}-request-count-low`. | `string` | `null` | no |
| <a name="input_alb_arn"></a> [alb\_arn](#input\_alb\_arn) | ARN of the ALB used for ALB-based scaling. Required when `scaling_approach` is `request_count` and `create_lb` is false. When `create_lb` is true the module's own ALB is used automatically. | `string` | `null` | no |
| <a name="input_alb_down_datapoints_to_alarm"></a> [alb\_down\_datapoints\_to\_alarm](#input\_alb\_down\_datapoints\_to\_alarm) | (optional) Datapoints within `scaling_evaluation_periods` that must breach before the `request_count` scale-down alarm fires. | `number` | `1` | no |
| <a name="input_alb_down_treat_missing_data"></a> [alb\_down\_treat\_missing\_data](#input\_alb\_down\_treat\_missing\_data) | (optional) How the `request_count` scale-down alarm treats missing datapoints. The ALB publishes no request metrics for a period with no requests, so set this to `breaching` to let an idle service scale down. | `string` | `"missing"` | no |
| <a name="input_alb_metric_name"></a> [alb\_metric\_name](#input\_alb\_metric\_name) | (optional) ALB metric the `request_count` scaling alarms watch. `RequestCountPerTarget` divides requests by the number of healthy targets, so it drops whenever tasks are added. `RequestCount` is the total number of requests the target group receives, which does not depend on how many tasks are healthy. Size `alb_scale_up_threshold` and `alb_scale_down_threshold` to the chosen metric. | `string` | `"RequestCountPerTarget"` | no |
| <a name="input_alb_scale_down_policy_name"></a> [alb\_scale\_down\_policy\_name](#input\_alb\_scale\_down\_policy\_name) | Override name for the ALB scale-down autoscaling policy. Defaults to `${local.name}-request-count-scale-down-policy`. | `string` | `null` | no |
| <a name="input_alb_scale_down_threshold"></a> [alb\_scale\_down\_threshold](#input\_alb\_scale\_down\_threshold) | Value of `alb_metric_name` below which a scale-down event is triggered when `scaling_approach` is `request_count`. | `number` | `70` | no |
| <a name="input_alb_scale_up_policy_name"></a> [alb\_scale\_up\_policy\_name](#input\_alb\_scale\_up\_policy\_name) | Override name for the ALB scale-up autoscaling policy. Defaults to `${local.name}-request-count-scale-up-policy`. | `string` | `null` | no |
| <a name="input_alb_scale_up_threshold"></a> [alb\_scale\_up\_threshold](#input\_alb\_scale\_up\_threshold) | Value of `alb_metric_name` that triggers a scale-up event when `scaling_approach` is `request_count`. | `number` | `140` | no |
| <a name="input_alb_ssl_policy"></a> [alb\_ssl\_policy](#input\_alb\_ssl\_policy) | SSL policy to use for an Application Load Balancer application. | `string` | `"ELBSecurityPolicy-TLS13-1-2-2021-06"` | no |
| <a name="input_alb_target_group_arn"></a> [alb\_target\_group\_arn](#input\_alb\_target\_group\_arn) | ARN of the ALB target group used for ALB-based scaling. Required when `scaling_approach` is `request_count` and `create_lb` is false. When `create_lb` is true the module's own target group is used automatically. | `string` | `null` | no |
| <a name="input_alb_up_datapoints_to_alarm"></a> [alb\_up\_datapoints\_to\_alarm](#input\_alb\_up\_datapoints\_to\_alarm) | (optional) Datapoints within `scaling_evaluation_periods` that must breach before the `request_count` scale-up alarm fires. | `number` | `1` | no |
| <a name="input_alb_up_treat_missing_data"></a> [alb\_up\_treat\_missing\_data](#input\_alb\_up\_treat\_missing\_data) | (optional) How the `request_count` scale-up alarm treats missing datapoints. The ALB publishes no request metrics for a period with no requests. | `string` | `"missing"` | no |
| <a name="input_aliases"></a> [aliases](#input\_aliases) | CNAME(s) that are allowed to be used for this service. Default is `product`.`hosted_zone`. e.g. [product.example.com] --> [product.example.com] | `list(string)` | `null` | no |
| <a name="input_alpn_policy"></a> [alpn\_policy](#input\_alpn\_policy) | Name of the Application-Layer Protocol Negotiation (ALPN) policy. Can be set if protocol is TLS. Valid values are HTTP1Only, HTTP2Only, HTTP2Optional, HTTP2Preferred, and None. | `string` | `"HTTP2Preferred"` | no |
| <a name="input_awslogs_driver_mode"></a> [awslogs\_driver\_mode](#input\_awslogs\_driver\_mode) | (optional) awslogs driver mode. Set this to `blocking` if you would rather have an outage than lose logs. | `string` | `"non-blocking"` | no |
| <a name="input_cluster"></a> [cluster](#input\_cluster) | Name of the ECS Cluster this service runs in. If null, one will be created based on the product | `string` | `null` | no |
| <a name="input_cluster_ec2_backed"></a> [cluster\_ec2\_backed](#input\_cluster\_ec2\_backed) | Whether or not to provision an autoscaled EC2 fleet to back the cluster | `bool` | `false` | no |
| <a name="input_cluster_instance_type"></a> [cluster\_instance\_type](#input\_cluster\_instance\_type) | Instance type to use for EC2 backed cluster | `string` | `"m7a.xlarge"` | no |
| <a name="input_cluster_launch_template_version"></a> [cluster\_launch\_template\_version](#input\_cluster\_launch\_template\_version) | Version of the launch template to use | `string` | `"$Latest"` | no |
| <a name="input_cluster_max_instance_lifetime"></a> [cluster\_max\_instance\_lifetime](#input\_cluster\_max\_instance\_lifetime) | Maximum lifetime for an instance in the autoscaling group | `number` | `604800` | no |
| <a name="input_cluster_max_size"></a> [cluster\_max\_size](#input\_cluster\_max\_size) | Maximum size for the autoscaling group to scale out to for the cluster | `number` | `25` | no |
| <a name="input_cluster_maximum_scaling_step_size"></a> [cluster\_maximum\_scaling\_step\_size](#input\_cluster\_maximum\_scaling\_step\_size) | Capacity provider maximum scaling step size | `number` | `10` | no |
| <a name="input_cluster_min_size"></a> [cluster\_min\_size](#input\_cluster\_min\_size) | Minimum size for the autoscaling group to scale out to for the cluster | `number` | `3` | no |
| <a name="input_cluster_minimum_scaling_step_size"></a> [cluster\_minimum\_scaling\_step\_size](#input\_cluster\_minimum\_scaling\_step\_size) | Capacity provider maximum scaling step size | `number` | `1` | no |
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | Name of the cluster | `string` | `null` | no |
| <a name="input_cluster_protect_from_scale_in"></a> [cluster\_protect\_from\_scale\_in](#input\_cluster\_protect\_from\_scale\_in) | Allow ECS to protect instances running tasks from being terminated while tasks are running on them. Must be false when destroying cluster | `bool` | `true` | no |
| <a name="input_cluster_role_policy_json"></a> [cluster\_role\_policy\_json](#input\_cluster\_role\_policy\_json) | (optional) IAM policy to attach to role used for the instance profile of instances in this cluster | `string` | `null` | no |
| <a name="input_cluster_target_capacity"></a> [cluster\_target\_capacity](#input\_cluster\_target\_capacity) | Capacity provider target capacity | `number` | `75` | no |
| <a name="input_cnames"></a> [cnames](#input\_cnames) | CNAME(s) that are going to be created for this service in the hosted\_zone. This can be set to [] to avoid creating a CNAME for the app. This can be useful for CDNs. Default is `product`. e.g. [product] --> [product.example.com] | `list(string)` | `null` | no |
| <a name="input_command"></a> [command](#input\_command) | (optional) command to run in the container as an array. e.g. ["sleep", "10"]. If null, does not set a command in the task definition. | `list(string)` | `null` | no |
| <a name="input_container_definitions"></a> [container\_definitions](#input\_container\_definitions) | (optional) JSON container definitions for task | `string` | `null` | no |
| <a name="input_container_name"></a> [container\_name](#input\_container\_name) | (optional) name for the container to have | `string` | `null` | no |
| <a name="input_container_port"></a> [container\_port](#input\_container\_port) | (optional) port the container is exposing | `number` | `80` | no |
| <a name="input_container_protocol"></a> [container\_protocol](#input\_container\_protocol) | Protocol to use in connection to the container | `string` | `"HTTP"` | no |
| <a name="input_cpu_count_scaling"></a> [cpu\_count\_scaling](#input\_cpu\_count\_scaling) | Use CPU CloudWatch metric for scaling | `bool` | `true` | no |
| <a name="input_cpu_memory_down_datapoints_to_alarm"></a> [cpu\_memory\_down\_datapoints\_to\_alarm](#input\_cpu\_memory\_down\_datapoints\_to\_alarm) | (optional) Datapoints within `scaling_evaluation_periods` that must breach before the `step_scaling` CPU and memory scale-down alarms fire. Defaults to all of them. | `number` | `null` | no |
| <a name="input_cpu_memory_down_treat_missing_data"></a> [cpu\_memory\_down\_treat\_missing\_data](#input\_cpu\_memory\_down\_treat\_missing\_data) | (optional) How the `step_scaling` CPU and memory scale-down alarms treat missing datapoints. | `string` | `"missing"` | no |
| <a name="input_cpu_memory_up_datapoints_to_alarm"></a> [cpu\_memory\_up\_datapoints\_to\_alarm](#input\_cpu\_memory\_up\_datapoints\_to\_alarm) | (optional) Datapoints within `scaling_evaluation_periods` that must breach before the `step_scaling` CPU and memory scale-up alarms fire. Defaults to all of them. | `number` | `null` | no |
| <a name="input_cpu_memory_up_treat_missing_data"></a> [cpu\_memory\_up\_treat\_missing\_data](#input\_cpu\_memory\_up\_treat\_missing\_data) | (optional) How the `step_scaling` CPU and memory scale-up alarms treat missing datapoints. | `string` | `"missing"` | no |
| <a name="input_cpu_reservation"></a> [cpu\_reservation](#input\_cpu\_reservation) | (optional) CPU reservation for task | `number` | `256` | no |
| <a name="input_create_attach_eip_to_nlb"></a> [create\_attach\_eip\_to\_nlb](#input\_create\_attach\_eip\_to\_nlb) | Create EIPs for each subnet and attach them to the NLB (public only) | `bool` | `false` | no |
| <a name="input_create_http_listener_rules"></a> [create\_http\_listener\_rules](#input\_create\_http\_listener\_rules) | (optional) Create the application listener rules on the HTTP listener. When null, rules are created whenever the HTTP listener's default action is `fixed_response` (otherwise the listener redirects or forwards everything and rules would be unreachable). Set to false for an HTTP listener that rejects every request. | `bool` | `null` | no |
| <a name="input_create_lb"></a> [create\_lb](#input\_create\_lb) | Create load balancer for service. If creating a virtual node, will ignore value. | `bool` | `true` | no |
| <a name="input_custom_http_headers"></a> [custom\_http\_headers](#input\_custom\_http\_headers) | (optional) Custom HTTP headers for application load balancers. Format should be a list of maps with `name` and `value` keys. e.g. [{ name = "header1", value = "value1"}, { name = "header2", value = "value2"}] | `list(object({ name = string, value = string }))` | `[]` | no |
| <a name="input_custom_metric_step_scaling"></a> [custom\_metric\_step\_scaling](#input\_custom\_metric\_step\_scaling) | List of step-scaling policies (distinct high/low alarms and scale up/down policies) driven by user-provided CloudWatch metrics. `scale_up` and `scale_down` each specify their own metric independently, so you can scale out on one metric and scale in on a different one. Only used when `scaling_approach` is `custom_metric_step_scaling`. | <pre>list(object({<br/>    name = string<br/><br/>    scale_up = object({<br/>      namespace           = string<br/>      metric_name         = string<br/>      statistic           = optional(string, "Average")<br/>      dimensions          = optional(map(string), {})<br/>      period              = optional(number, 60)<br/>      evaluation_periods  = optional(number, 1)<br/>      datapoints_to_alarm = optional(number)<br/>      threshold           = number<br/>      adjustment          = optional(number, 1)<br/>      cooldown            = optional(number, 60)<br/>      treat_missing_data  = optional(string, "missing")<br/>      comparison_operator = optional(string, "GreaterThanOrEqualToThreshold")<br/>      # Override the generated "${local.name}-${name}-high" alarm name, e.g. to match a pre-existing alarm and avoid replacement.<br/>      alarm_name = optional(string)<br/>      # Override the generated "${local.name}-${name}-scale-up-policy" policy name, e.g. to match a pre-existing policy and avoid replacement.<br/>      policy_name = optional(string)<br/>      # metric_interval_lower_bound for the single step_adjustment; default matches AWS's typical single-step convention.<br/>      lower_bound = optional(number, 0)<br/>    })<br/><br/>    scale_down = object({<br/>      namespace           = string<br/>      metric_name         = string<br/>      statistic           = optional(string, "Average")<br/>      dimensions          = optional(map(string), {})<br/>      period              = optional(number, 60)<br/>      evaluation_periods  = optional(number, 1)<br/>      datapoints_to_alarm = optional(number)<br/>      threshold           = number<br/>      adjustment          = optional(number, -1)<br/>      cooldown            = optional(number, 300)<br/>      treat_missing_data  = optional(string, "missing")<br/>      comparison_operator = optional(string, "LessThanOrEqualToThreshold")<br/>      # Override the generated "${local.name}-${name}-low" alarm name, e.g. to match a pre-existing alarm and avoid replacement.<br/>      alarm_name = optional(string)<br/>      # Override the generated "${local.name}-${name}-scale-down-policy" policy name, e.g. to match a pre-existing policy and avoid replacement.<br/>      policy_name = optional(string)<br/>      # metric_interval_upper_bound for the single step_adjustment; default matches AWS's typical single-step convention.<br/>      upper_bound = optional(number, 0)<br/>    })<br/>  }))</pre> | `[]` | no |
| <a name="input_custom_metric_target_tracking_scaling"></a> [custom\_metric\_target\_tracking\_scaling](#input\_custom\_metric\_target\_tracking\_scaling) | List of TARGET-TRACKING scaling policies driven by user-provided CloudWatch metrics (AWS auto-manages both scale-out and scale-in around a single target value). Only used when `scaling_approach` is `custom_metric_target_tracking`. Each entry creates its own aws\_appautoscaling\_policy. | <pre>list(object({<br/>    name               = string<br/>    namespace          = string<br/>    metric_name        = string<br/>    statistic          = optional(string, "Average")<br/>    unit               = optional(string)<br/>    dimensions         = optional(map(string), {})<br/>    target_value       = number<br/>    scale_in_cooldown  = optional(number)<br/>    scale_out_cooldown = optional(number)<br/>    disable_scale_in   = optional(bool, false)<br/>  }))</pre> | `[]` | no |
| <a name="input_custom_target_group_arns"></a> [custom\_target\_group\_arns](#input\_custom\_target\_group\_arns) | List of existing ALB target group ARNs to attach to the service instead of creating a new load balancer. | `list(string)` | `[]` | no |
| <a name="input_deployment_maximum_percent"></a> [deployment\_maximum\_percent](#input\_deployment\_maximum\_percent) | The upper limit (as a percentage of the service's desiredCount) of the number of running tasks that can be running in a service during a deployment | `number` | `150` | no |
| <a name="input_deployment_minimum_healthy_percent"></a> [deployment\_minimum\_healthy\_percent](#input\_deployment\_minimum\_healthy\_percent) | The lower limit (as a percentage of the service's desiredCount) of the number of running tasks that must remain running and healthy in a service during a deployment | `number` | `100` | no |
| <a name="input_dns_evaluate_target_health"></a> [dns\_evaluate\_target\_health](#input\_dns\_evaluate\_target\_health) | evaluate health of endpoints by querying DNS records | `bool` | `false` | no |
| <a name="input_drop_invalid_header_fields"></a> [drop\_invalid\_header\_fields](#input\_drop\_invalid\_header\_fields) | (optional) Have the application load balancer drop HTTP headers whose names are not valid<br/>(anything other than letters, digits and hyphens) instead of passing them to the targets.<br/>Defaults to `false`, the AWS default, so adopting this version changes nothing on its own.<br/>Ignored for network load balancers. Recommended `true` (AWS Security Hub control ELB.4). | `bool` | `false` | no |
| <a name="input_efs_mounts"></a> [efs\_mounts](#input\_efs\_mounts) | (optional) efs mount set of objects. Components should include dns\_name, container\_mount\_point, efs\_mount\_point | <pre>set(object({<br/>    file_system_id = string<br/>    efs_path       = string<br/>    container_path = string<br/>  }))</pre> | `[]` | no |
| <a name="input_enable_application_signals"></a> [enable\_application\_signals](#input\_enable\_application\_signals) | (optional) if set to true, will enable CW Application Signals | `bool` | `false` | no |
| <a name="input_enable_circuit_breaker"></a> [enable\_circuit\_breaker](#input\_enable\_circuit\_breaker) | Enables ECS circuit breaker | `bool` | `true` | no |
| <a name="input_enable_circuit_breaker_rollback"></a> [enable\_circuit\_breaker\_rollback](#input\_enable\_circuit\_breaker\_rollback) | Enables ECS circuit breaker rollback | `bool` | `true` | no |
| <a name="input_enable_cross_zone_load_balancing"></a> [enable\_cross\_zone\_load\_balancing](#input\_enable\_cross\_zone\_load\_balancing) | Enable cross-zone load balancing for NLBs. ALB have this enabled by default and cannot be disabled. | `string` | `true` | no |
| <a name="input_enable_deletion_protection"></a> [enable\_deletion\_protection](#input\_enable\_deletion\_protection) | (optional) Protect the load balancer from deletion. Defaults to `false`, matching what existing<br/>consumers already have in AWS so that adopting this module changes nothing on its own.<br/><br/>A module call cannot set `lifecycle { prevent_destroy }`, so a load balancer adopted into this<br/>module loses whatever Terraform-side guard it had. Setting this to `true` is the provider-native<br/>replacement, and unlike a pipeline check it also stops a delete issued from a local apply or the<br/>console. Worth enabling deliberately for anything serving production traffic. | `bool` | `false` | no |
| <a name="input_enable_execute_command"></a> [enable\_execute\_command](#input\_enable\_execute\_command) | Enables `ecs exec`. If null, will enable if not on prod | `bool` | `null` | no |
| <a name="input_entrypoint"></a> [entrypoint](#input\_entrypoint) | (optional) entrypoint to run in the container as an array. e.g. ["sleep", "10"]. If null, does not set an entrypoint in the task definition. | `list(string)` | `null` | no |
| <a name="input_env_vars"></a> [env\_vars](#input\_env\_vars) | (optional) environment variables to be passed to the container. By default, only passes SSM\_PATH | `set(map(any))` | `null` | no |
| <a name="input_envoy_tag"></a> [envoy\_tag](#input\_envoy\_tag) | (optional) tag for envoy. Update periodically if using App Mesh. | `string` | `"v1.23.1.0-prod"` | no |
| <a name="input_extra_acm_arns"></a> [extra\_acm\_arns](#input\_extra\_acm\_arns) | List of additional ACM certificate ARNs to attach to the HTTPS and NLB listeners. | `list(string)` | `[]` | no |
| <a name="input_extra_http_listener_rules"></a> [extra\_http\_listener\_rules](#input\_extra\_http\_listener\_rules) | (optional) Additional HTTP listener rules to create for ALB host-header redirects. Each rule specifies host headers to match and redirect configuration. Priority is automatically assigned after application rules. | <pre>list(object({<br/>    host_headers         = list(string)<br/>    redirect_protocol    = optional(string, "HTTP")<br/>    redirect_status_code = optional(string, "HTTP_301")<br/>    redirect_host        = string<br/>    redirect_path        = optional(string, "/")<br/>    redirect_query       = optional(string, "")<br/>  }))</pre> | `[]` | no |
| <a name="input_extra_https_listener_rules"></a> [extra\_https\_listener\_rules](#input\_extra\_https\_listener\_rules) | (optional) Additional HTTPS listener rules to create for ALB host-header redirects. Each rule specifies host headers to match and redirect configuration. Priority is automatically assigned after application rules. | <pre>list(object({<br/>    host_headers         = list(string)<br/>    redirect_protocol    = optional(string, "HTTPS")<br/>    redirect_status_code = optional(string, "HTTP_301")<br/>    redirect_host        = string<br/>    redirect_path        = optional(string, "/")<br/>    redirect_query       = optional(string, "")<br/>  }))</pre> | `[]` | no |
| <a name="input_extra_lb_security_group_ids"></a> [extra\_lb\_security\_group\_ids](#input\_extra\_lb\_security\_group\_ids) | (optional) List of additional security group IDs to attach to the load balancer, alongside the module-managed load balancer security group. Ignored when no load balancer is created. | `list(string)` | `[]` | no |
| <a name="input_extra_role_policy_json"></a> [extra\_role\_policy\_json](#input\_extra\_role\_policy\_json) | (optional) Extra IAM policy to attach to role used for this task without replacing defaults | `string` | `null` | no |
| <a name="input_extra_service_security_group_ids"></a> [extra\_service\_security\_group\_ids](#input\_extra\_service\_security\_group\_ids) | (optional) List of additional security group IDs to attach to the ECS service tasks, alongside the module-managed service security group. | `list(string)` | `[]` | no |
| <a name="input_extra_task_execution_role_policy_json"></a> [extra\_task\_execution\_role\_policy\_json](#input\_extra\_task\_execution\_role\_policy\_json) | (optional) Extra IAM policy to attach to task execution role used for this task without replacing defaults | `string` | `null` | no |
| <a name="input_fargate_base"></a> [fargate\_base](#input\_fargate\_base) | Minimum number of tasks to run on the FARGATE capacity provider before weights are applied. Only takes effect when fargate\_weight and/or fargate\_spot\_weight is set. AWS allows a non-zero base on only one capacity provider in the strategy. | `number` | `0` | no |
| <a name="input_fargate_spot_base"></a> [fargate\_spot\_base](#input\_fargate\_spot\_base) | Minimum number of tasks to run on the FARGATE\_SPOT capacity provider before weights are applied. Only takes effect when fargate\_weight and/or fargate\_spot\_weight is set. AWS allows a non-zero base on only one capacity provider in the strategy. | `number` | `0` | no |
| <a name="input_fargate_spot_weight"></a> [fargate\_spot\_weight](#input\_fargate\_spot\_weight) | Relative weight for the FARGATE\_SPOT capacity provider. Set together with fargate\_weight to run the service across a mix of FARGATE and FARGATE\_SPOT instead of using launch\_type. | `number` | `null` | no |
| <a name="input_fargate_weight"></a> [fargate\_weight](#input\_fargate\_weight) | Relative weight for the FARGATE capacity provider. Set together with fargate\_spot\_weight to run the service across a mix of FARGATE and FARGATE\_SPOT instead of using launch\_type. | `number` | `null` | no |
| <a name="input_force_new_deployment"></a> [force\_new\_deployment](#input\_force\_new\_deployment) | Enable force a new task deployment of the service. Set to true when changing launch\_type or capacity\_provider\_strategy. | `bool` | `false` | no |
| <a name="input_health_check_grace_period_seconds"></a> [health\_check\_grace\_period\_seconds](#input\_health\_check\_grace\_period\_seconds) | Seconds to ignore failing load balancer health checks on newly instantiated tasks. | `number` | `null` | no |
| <a name="input_healthcheck_healthy_threshold"></a> [healthcheck\_healthy\_threshold](#input\_healthcheck\_healthy\_threshold) | The number of consecutive health checks successes required before considering an unhealthy target healthy | `number` | `3` | no |
| <a name="input_healthcheck_interval"></a> [healthcheck\_interval](#input\_healthcheck\_interval) | The approximate amount of time, in seconds, between health checks of an individual target | `number` | `10` | no |
| <a name="input_healthcheck_matcher"></a> [healthcheck\_matcher](#input\_healthcheck\_matcher) | The HTTP codes to use when checking for a successful response from a target | `string` | `200` | no |
| <a name="input_healthcheck_path"></a> [healthcheck\_path](#input\_healthcheck\_path) | The destination for the health check request | `string` | `null` | no |
| <a name="input_healthcheck_protocol"></a> [healthcheck\_protocol](#input\_healthcheck\_protocol) | The protocol to use to connect with the target | `string` | `null` | no |
| <a name="input_healthcheck_timeout"></a> [healthcheck\_timeout](#input\_healthcheck\_timeout) | The amount of time, in seconds, during which no response means a failed health check | `number` | `6` | no |
| <a name="input_healthcheck_unhealthy_threshold"></a> [healthcheck\_unhealthy\_threshold](#input\_healthcheck\_unhealthy\_threshold) | The number of consecutive health check failures required before considering the target unhealthy | `number` | `3` | no |
| <a name="input_hosted_zone"></a> [hosted\_zone](#input\_hosted\_zone) | Name of the hosted zone for DNS. e.g. hosted\_zone = example.org --> service.example.org. Based on the is\_hosted\_zone\_private, this is the primary or the private hosted zone. | `string` | `null` | no |
| <a name="input_http_listener_action"></a> [http\_listener\_action](#input\_http\_listener\_action) | (optional) Default action of the HTTP listener. Valid values are `redirect` (to HTTPS), `forward` (to the target group) and `fixed_response`.<br/><br/>When null the action is derived as before: `fixed_response` when there is no HTTPS listener, otherwise `redirect` or `forward` according to `http_redirect`.<br/><br/>Set this to `fixed_response` explicitly to get an HTTP listener that rejects by default *alongside* an HTTPS listener, so both listeners serve traffic only through their listener rules. `redirect` and `forward` still require an HTTPS listener. | `string` | `null` | no |
| <a name="input_http_port"></a> [http\_port](#input\_http\_port) | HTTP port number. | `number` | `"80"` | no |
| <a name="input_http_redirect"></a> [http\_redirect](#input\_http\_redirect) | Redirect HTTP traffic to HTTPS. If set to false, HTTP traffic will be forwarded to the target groups | `bool` | `true` | no |
| <a name="input_https_port"></a> [https\_port](#input\_https\_port) | HTTPS port number. | `number` | `"443"` | no |
| <a name="input_idle_timeout"></a> [idle\_timeout](#input\_idle\_timeout) | Idle timeout for the load balancer. If null, will use whatever the default is for the load balancer type. | `number` | `null` | no |
| <a name="input_image_repo"></a> [image\_repo](#input\_image\_repo) | (optional) image repo. e.g. image\_repo = nginx --> nginx:image\_tag | `string` | `"nginx"` | no |
| <a name="input_image_tag"></a> [image\_tag](#input\_image\_tag) | (optional) tag of the image. e.g. image\_tag = latest --> image\_repo:latest | `string` | `"alpine"` | no |
| <a name="input_internal"></a> [internal](#input\_internal) | Use an internal load balancer. If null, will be internal when the service is private. | `bool` | `null` | no |
| <a name="input_is_hosted_zone_private"></a> [is\_hosted\_zone\_private](#input\_is\_hosted\_zone\_private) | Is the route53 zone private or not. | `bool` | `false` | no |
| <a name="input_launch_type"></a> [launch\_type](#input\_launch\_type) | The launch type on which to run your service | `string` | `"FARGATE"` | no |
| <a name="input_lb_deregistration_delay"></a> [lb\_deregistration\_delay](#input\_lb\_deregistration\_delay) | (optional) task deregistration delay for the load balancer | `number` | `300` | no |
| <a name="input_lb_ingress_cidr_blocks"></a> [lb\_ingress\_cidr\_blocks](#input\_lb\_ingress\_cidr\_blocks) | CIDR blocks allowed to reach the load balancer (HTTP/HTTPS ingress). Defaults to open internet access. | `list(string)` | <pre>[<br/>  "0.0.0.0/0"<br/>]</pre> | no |
| <a name="input_lb_scheme"></a> [lb\_scheme](#input\_lb\_scheme) | Scheme for the load balancer and subnet selection. "public" creates an internet-facing LB in public subnets. "internal" creates an internal LB in private subnets. | `string` | `"public"` | no |
| <a name="input_listener_default_message_body"></a> [listener\_default\_message\_body](#input\_listener\_default\_message\_body) | (optional) Body returned with the listeners' default fixed response. Null sends an empty body. | `string` | `null` | no |
| <a name="input_listener_default_status_code"></a> [listener\_default\_status\_code](#input\_listener\_default\_status\_code) | (optional) HTTP status code returned by the default `fixed-response` action of the HTTP and HTTPS listeners. Requests that match no listener rule get this. Set it to match an existing listener you are adopting, since a differing status code is an in-place listener update that briefly changes what unmatched requests receive. | `string` | `"403"` | no |
| <a name="input_listener_rule_host_header"></a> [listener\_rule\_host\_header](#input\_listener\_rule\_host\_header) | (optional) Match the service's aliases with a `host_header` condition on the application listener rules. Set to false to route on `custom_http_headers` alone — for a service reachable only through a CDN that injects a shared secret header, say, where the host header varies. With this false a single rule is created per listener instead of one per alias, and `custom_http_headers` must be non-empty because a listener rule needs at least one condition. | `bool` | `true` | no |
| <a name="input_load_balancer_name"></a> [load\_balancer\_name](#input\_load\_balancer\_name) | Load balancer name. Will default to product if not defined. | `string` | `null` | no |
| <a name="input_load_balancer_sg_description"></a> [load\_balancer\_sg\_description](#input\_load\_balancer\_sg\_description) | (optional) Description for the load balancer security group. Defaults to<br/>`Controls access to <name> load balancer`.<br/><br/>`description` is ForceNew on aws\_security\_group, so adopting a security group that already exists<br/>under a different description replaces it -- and replacing a load balancer's security group is<br/>not something to do by accident. Set this to the existing description to adopt the group in place. | `string` | `null` | no |
| <a name="input_load_balancer_sg_name"></a> [load\_balancer\_sg\_name](#input\_load\_balancer\_sg\_name) | Name of the load balancer security group. Used as a prefix unless `use_sg_name_prefix` is false. If null, will use `${local.load_balancer_name}-sg-` (prefix) or `${local.load_balancer_name}-sg` (exact name). | `string` | `null` | no |
| <a name="input_load_balancer_type"></a> [load\_balancer\_type](#input\_load\_balancer\_type) | Type of load balancer to use. application, network or gateway. | `string` | `"application"` | no |
| <a name="input_log_group_class"></a> [log\_group\_class](#input\_log\_group\_class) | (Optional) log class of the log group. Possible values are: STANDARD or INFREQUENT\_ACCESS | `string` | `"INFREQUENT_ACCESS"` | no |
| <a name="input_log_group_name"></a> [log\_group\_name](#input\_log\_group\_name) | (optional) name for the log group | `string` | `null` | no |
| <a name="input_max_capacity"></a> [max\_capacity](#input\_max\_capacity) | The maximum capacity of tasks for this service | `number` | `2` | no |
| <a name="input_memory_count_scaling"></a> [memory\_count\_scaling](#input\_memory\_count\_scaling) | Use Memory CloudWatch metric for scaling | `bool` | `false` | no |
| <a name="input_memory_reservation"></a> [memory\_reservation](#input\_memory\_reservation) | (optional) memory reservation for task | `number` | `512` | no |
| <a name="input_mesh_name"></a> [mesh\_name](#input\_mesh\_name) | (optional) the name for the App Mesh this task is associated with. If null, ignored | `string` | `null` | no |
| <a name="input_metric_aggregation_type"></a> [metric\_aggregation\_type](#input\_metric\_aggregation\_type) | (optional) How CloudWatch aggregates the metric's datapoints when evaluating which step adjustment<br/>to apply, for every step-scaling policy this module creates.<br/><br/>This is distinct from the alarm statistic (`sqs_up_statistic` and friends), which controls how the<br/>alarm itself evaluates the metric. It only has an observable effect when a policy defines more<br/>than one step; with a single step the same adjustment is chosen either way. | `string` | `"Average"` | no |
| <a name="input_min_capacity"></a> [min\_capacity](#input\_min\_capacity) | The minimum capacity of tasks for this service | `number` | `1` | no |
| <a name="input_name"></a> [name](#input\_name) | Name of the service. Will default to product if not defined. | `string` | `null` | no |
| <a name="input_namespace_id"></a> [namespace\_id](#input\_namespace\_id) | Namespace ID. | `string` | `null` | no |
| <a name="input_network_mode"></a> [network\_mode](#input\_network\_mode) | (optional) network mode for the task | `string` | `"awsvpc"` | no |
| <a name="input_newrelic_secret_arn"></a> [newrelic\_secret\_arn](#input\_newrelic\_secret\_arn) | ARN for AWS Secrets Manager secret of New Relic Insights insert key. | `string` | `null` | no |
| <a name="input_newrelic_secret_name"></a> [newrelic\_secret\_name](#input\_newrelic\_secret\_name) | Name for AWS Secrets Manager secret of New Relic Insights insert key. | `string` | `null` | no |
| <a name="input_nlb_protocol"></a> [nlb\_protocol](#input\_nlb\_protocol) | Protocol for the network load balancer used in this service. Ignored for application load balancers. | `string` | `"TLS"` | no |
| <a name="input_nlb_ssl_policy"></a> [nlb\_ssl\_policy](#input\_nlb\_ssl\_policy) | SSL policy to use for a Network Load Balancer application. | `string` | `"ELBSecurityPolicy-TLS13-1-2-2021-06"` | no |
| <a name="input_platform_version"></a> [platform\_version](#input\_platform\_version) | The platform version on which to run your service | `string` | `"LATEST"` | no |
| <a name="input_private_subnets"></a> [private\_subnets](#input\_private\_subnets) | Private subnets for the service. If null, private subnets will be looked up based on environment tag. | `list(string)` | `null` | no |
| <a name="input_propagate_tags"></a> [propagate\_tags](#input\_propagate\_tags) | Specifies whether to propagate the tags from the task definition or the service to the tasks | `string` | `"SERVICE"` | no |
| <a name="input_public_subnets"></a> [public\_subnets](#input\_public\_subnets) | Public subnets for the service. If null, public subnets will be looked up based on environment tag. | `list(string)` | `null` | no |
| <a name="input_pythonpath"></a> [pythonpath](#input\_pythonpath) | (optional) PYTHONPATH of the application; required by the cwagent sidecar container | `string` | `":"` | no |
| <a name="input_requests_count_scaling"></a> [requests\_count\_scaling](#input\_requests\_count\_scaling) | Use RequestCountPerTarget CloudWatch metric for scaling | `bool` | `false` | no |
| <a name="input_requires_compatibilities"></a> [requires\_compatibilities](#input\_requires\_compatibilities) | (optional) capabilities that the task requires | `set(string)` | <pre>[<br/>  "FARGATE"<br/>]</pre> | no |
| <a name="input_restricted_sg"></a> [restricted\_sg](#input\_restricted\_sg) | SG to receive restricted service access. If null, no sg will be configured to connect | `string` | `null` | no |
| <a name="input_retention_in_days"></a> [retention\_in\_days](#input\_retention\_in\_days) | (optional) log retention in days | `number` | `7` | no |
| <a name="input_role_policy_json"></a> [role\_policy\_json](#input\_role\_policy\_json) | (optional) IAM policy to attach to role used for this task and replace defaults | `string` | `null` | no |
| <a name="input_route_priority"></a> [route\_priority](#input\_route\_priority) | Starting route priority, incremented by each listener rule | `number` | `10` | no |
| <a name="input_runtime_platform"></a> [runtime\_platform](#input\_runtime\_platform) | (optional) Runtime platform for the task. Defaults to LINUX operating system family w/ CPU architecture x86\_64. | <pre>object({<br/>    operating_system_family = optional(string, "LINUX")<br/>    cpu_architecture        = optional(string, "X86_64")<br/>  })</pre> | <pre>{<br/>  "cpu_architecture": "X86_64",<br/>  "operating_system_family": "LINUX"<br/>}</pre> | no |
| <a name="input_scale_down_adjustment"></a> [scale\_down\_adjustment](#input\_scale\_down\_adjustment) | Tasks to add on scale up | `number` | `-1` | no |
| <a name="input_scale_down_cooldown"></a> [scale\_down\_cooldown](#input\_scale\_down\_cooldown) | Scale down cooldown in minutes | `number` | `5` | no |
| <a name="input_scale_down_cpu_threshold"></a> [scale\_down\_cpu\_threshold](#input\_scale\_down\_cpu\_threshold) | Threshold at which CPU utilization triggers a scale down event | `number` | `20` | no |
| <a name="input_scale_down_memory_threshold"></a> [scale\_down\_memory\_threshold](#input\_scale\_down\_memory\_threshold) | Threshold at which Memory utilization triggers a scale down event | `number` | `20` | no |
| <a name="input_scale_down_requests_count_per_target"></a> [scale\_down\_requests\_count\_per\_target](#input\_scale\_down\_requests\_count\_per\_target) | Threshold at which Request count per target triggers a scale down event | `number` | `70` | no |
| <a name="input_scale_up_adjustment"></a> [scale\_up\_adjustment](#input\_scale\_up\_adjustment) | Tasks to add on scale up | `number` | `2` | no |
| <a name="input_scale_up_cooldown"></a> [scale\_up\_cooldown](#input\_scale\_up\_cooldown) | Scale up cooldown in minutes | `number` | `1` | no |
| <a name="input_scale_up_cpu_threshold"></a> [scale\_up\_cpu\_threshold](#input\_scale\_up\_cpu\_threshold) | Threshold at which CPU utilization triggers a scale up event | `number` | `80` | no |
| <a name="input_scale_up_memory_threshold"></a> [scale\_up\_memory\_threshold](#input\_scale\_up\_memory\_threshold) | Threshold at which Memory utilization triggers a scale up event | `number` | `80` | no |
| <a name="input_scale_up_requests_count_per_target"></a> [scale\_up\_requests\_count\_per\_target](#input\_scale\_up\_requests\_count\_per\_target) | Threshold at which Request count per target triggers a scale up event | `number` | `140` | no |
| <a name="input_scale_up_steps"></a> [scale\_up\_steps](#input\_scale\_up\_steps) | (optional) Step adjustments for the scale-up policy of `scaling_approach` `step_scaling` (CPU/memory), `sqs` or `request_count`, so a bigger breach adds more tasks. Bounds are offsets from the threshold of the alarm that fired, in that alarm's metric units, not percentages. Steps must be in ascending order, start at `lower_bound = 0`, be contiguous, and the last one must leave `upper_bound` unset. Adjustments must be positive. Defaults to one step adding `scale_up_adjustment` tasks. Not supported with `requests_count_scaling = true`. | <pre>list(object({<br/>    lower_bound = number<br/>    upper_bound = optional(number)<br/>    adjustment  = number<br/>  }))</pre> | `null` | no |
| <a name="input_scaling_approach"></a> [scaling\_approach](#input\_scaling\_approach) | Approach to take with scaling. Valid values are `target_tracking`, `step_scaling`, `sqs`, `request_count`, `custom_metric_target_tracking`, `custom_metric_step_scaling` and `none` | `string` | `"target_tracking"` | no |
| <a name="input_scaling_evaluation_period"></a> [scaling\_evaluation\_period](#input\_scaling\_evaluation\_period) | Scaling evaluation period in seconds | `number` | `60` | no |
| <a name="input_scaling_evaluation_periods"></a> [scaling\_evaluation\_periods](#input\_scaling\_evaluation\_periods) | Number of periods over which data is compared to the threshold | `number` | `1` | no |
| <a name="input_secrets"></a> [secrets](#input\_secrets) | (optional) secrets to be passed to the container. By default none is passed | <pre>set(object({<br/>    name      = string<br/>    valueFrom = string<br/>  }))</pre> | `[]` | no |
| <a name="input_service_sg_name"></a> [service\_sg\_name](#input\_service\_sg\_name) | Name of the service security group. Used as a prefix unless `use_sg_name_prefix` is false. If null, will use `${local.name}-service-sg-` (prefix) or `${local.name}-service-sg` (exact name). | `string` | `null` | no |
| <a name="input_sqs_alarm_high_name"></a> [sqs\_alarm\_high\_name](#input\_sqs\_alarm\_high\_name) | Override name for the SQS high-watermark CloudWatch alarm. Defaults to `${local.name}-sqs-high`. | `string` | `null` | no |
| <a name="input_sqs_alarm_low_name"></a> [sqs\_alarm\_low\_name](#input\_sqs\_alarm\_low\_name) | Override name for the SQS low-watermark CloudWatch alarm. Defaults to `${local.name}-sqs-low`. | `string` | `null` | no |
| <a name="input_sqs_down_comparison_operator"></a> [sqs\_down\_comparison\_operator](#input\_sqs\_down\_comparison\_operator) | (optional) How the SQS scale-down alarm compares the metric to `sqs_visible_down_threshold`. | `string` | `"LessThanThreshold"` | no |
| <a name="input_sqs_down_datapoints_to_alarm"></a> [sqs\_down\_datapoints\_to\_alarm](#input\_sqs\_down\_datapoints\_to\_alarm) | (optional) Datapoints within the evaluation periods that must breach before the SQS scale-down alarm fires. Defaults to all of them. | `number` | `null` | no |
| <a name="input_sqs_down_evaluation_periods"></a> [sqs\_down\_evaluation\_periods](#input\_sqs\_down\_evaluation\_periods) | (optional) Number of periods the SQS scale-down alarm evaluates. Raise this to make scale-down deliberately slower than scale-up. | `number` | `1` | no |
| <a name="input_sqs_down_metric_name"></a> [sqs\_down\_metric\_name](#input\_sqs\_down\_metric\_name) | (optional) CloudWatch metric name for the SQS scale-down alarm. Falls back to `sqs_metric_name`. Set this to a different metric than the scale-up alarm to avoid scaling down while messages are still in flight — `ApproximateNumberOfMessagesNotVisible` or `ApproximateAgeOfOldestMessage`, for instance. | `string` | `null` | no |
| <a name="input_sqs_down_statistic"></a> [sqs\_down\_statistic](#input\_sqs\_down\_statistic) | (optional) Statistic applied to the metric of the SQS scale-down alarm. | `string` | `"Sum"` | no |
| <a name="input_sqs_down_treat_missing_data"></a> [sqs\_down\_treat\_missing\_data](#input\_sqs\_down\_treat\_missing\_data) | (optional) How the SQS scale-down alarm treats missing datapoints. SQS can stop publishing metrics for a queue that has been idle for hours, so set this to `breaching` to let an idle worker scale down. | `string` | `"missing"` | no |
| <a name="input_sqs_metric_name"></a> [sqs\_metric\_name](#input\_sqs\_metric\_name) | CloudWatch metric name to use for SQS-based scaling alarms. Defaults to `ApproximateNumberOfMessagesVisible`. Acts as the fallback for `sqs_up_metric_name` and `sqs_down_metric_name`. | `string` | `"ApproximateNumberOfMessagesVisible"` | no |
| <a name="input_sqs_period"></a> [sqs\_period](#input\_sqs\_period) | (optional) Period, in seconds, over which each SQS scaling alarm's metric is aggregated. | `number` | `60` | no |
| <a name="input_sqs_queue_name"></a> [sqs\_queue\_name](#input\_sqs\_queue\_name) | Name of the SQS queue to use for SQS-based scaling. Required when scaling\_approach is `sqs` | `string` | `""` | no |
| <a name="input_sqs_scale_down_policy_name"></a> [sqs\_scale\_down\_policy\_name](#input\_sqs\_scale\_down\_policy\_name) | Override name for the SQS scale-down autoscaling policy. Defaults to `${local.name}-sqs-scale-down-policy`. | `string` | `null` | no |
| <a name="input_sqs_scale_down_step_bound"></a> [sqs\_scale\_down\_step\_bound](#input\_sqs\_scale\_down\_step\_bound) | (optional) Which side of the alarm threshold the SQS scale-down step adjustment is bounded on.<br/><br/>Step adjustments are measured as a delta from the alarm threshold, and the bounds are asymmetric:<br/>the lower bound is **inclusive** and the upper bound is **exclusive**. Which one is correct<br/>therefore depends on the scale-down alarm's comparison operator.<br/><br/>- `upper` (default) suits `LessThanThreshold`. The metric is strictly below the threshold when the<br/>  alarm fires, so the delta is negative and falls inside `(-inf, 0)`.<br/>- `lower` suits `LessThanOrEqualToThreshold` where the metric settles *at* the threshold — for<br/>  example `ApproximateAgeOfOldestMessage <= 0`. The delta is then exactly `0`, which the exclusive<br/>  upper bound does **not** match, so the policy would never fire. `[0, +inf)` does match it.<br/><br/>Getting this wrong does not fail an apply; the service simply never scales back down. | `string` | `"upper"` | no |
| <a name="input_sqs_scale_up_policy_name"></a> [sqs\_scale\_up\_policy\_name](#input\_sqs\_scale\_up\_policy\_name) | Override name for the SQS scale-up autoscaling policy. Defaults to `${local.name}-sqs-scale-up-policy`. | `string` | `null` | no |
| <a name="input_sqs_up_comparison_operator"></a> [sqs\_up\_comparison\_operator](#input\_sqs\_up\_comparison\_operator) | (optional) How the SQS scale-up alarm compares the metric to `sqs_visible_up_threshold`. | `string` | `"GreaterThanThreshold"` | no |
| <a name="input_sqs_up_datapoints_to_alarm"></a> [sqs\_up\_datapoints\_to\_alarm](#input\_sqs\_up\_datapoints\_to\_alarm) | (optional) Datapoints within the evaluation periods that must breach before the SQS scale-up alarm fires. Defaults to all of them. | `number` | `null` | no |
| <a name="input_sqs_up_evaluation_periods"></a> [sqs\_up\_evaluation\_periods](#input\_sqs\_up\_evaluation\_periods) | (optional) Number of periods the SQS scale-up alarm evaluates. | `number` | `1` | no |
| <a name="input_sqs_up_metric_name"></a> [sqs\_up\_metric\_name](#input\_sqs\_up\_metric\_name) | (optional) CloudWatch metric name for the SQS scale-up alarm. Falls back to `sqs_metric_name`. | `string` | `null` | no |
| <a name="input_sqs_up_statistic"></a> [sqs\_up\_statistic](#input\_sqs\_up\_statistic) | (optional) Statistic applied to the metric of the SQS scale-up alarm. | `string` | `"Sum"` | no |
| <a name="input_sqs_up_treat_missing_data"></a> [sqs\_up\_treat\_missing\_data](#input\_sqs\_up\_treat\_missing\_data) | (optional) How the SQS scale-up alarm treats missing datapoints. | `string` | `"missing"` | no |
| <a name="input_sqs_visible_down_threshold"></a> [sqs\_visible\_down\_threshold](#input\_sqs\_visible\_down\_threshold) | Number of visible SQS messages below which a scale-down event is triggered | `number` | `10` | no |
| <a name="input_sqs_visible_up_threshold"></a> [sqs\_visible\_up\_threshold](#input\_sqs\_visible\_up\_threshold) | Number of visible SQS messages that triggers a scale-up event | `number` | `100` | no |
| <a name="input_ssm_path"></a> [ssm\_path](#input\_ssm\_path) | (optional) path to the ssm parameters you want pulled into your container during execution of the entrypoint | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Extra tags | `map(string)` | `{}` | no |
| <a name="input_target_cpu_utilization"></a> [target\_cpu\_utilization](#input\_target\_cpu\_utilization) | Target CPU utilization for scaling | `number` | `50` | no |
| <a name="input_target_group_name"></a> [target\_group\_name](#input\_target\_group\_name) | Target group name. Will default to product if not defined. | `string` | `null` | no |
| <a name="input_target_memory_utilization"></a> [target\_memory\_utilization](#input\_target\_memory\_utilization) | Target memory utilization for scaling | `number` | `50` | no |
| <a name="input_target_requests_count_per_target"></a> [target\_requests\_count\_per\_target](#input\_target\_requests\_count\_per\_target) | Target requests count per targe for scaling | `number` | `800` | no |
| <a name="input_task_def_arn"></a> [task\_def\_arn](#input\_task\_def\_arn) | Task definition ARN. If null, task will be created with default values, except that image\_repo and image\_tag may be defined. | `string` | `null` | no |
| <a name="input_task_execution_role_policy_json"></a> [task\_execution\_role\_policy\_json](#input\_task\_execution\_role\_policy\_json) | (optional) IAM policy to attach to task execution role used for this task and replace defaults | `string` | `null` | no |
| <a name="input_task_family"></a> [task\_family](#input\_task\_family) | (optional) task family for task. This is effectively the name of the task, without qualification of revision | `string` | `null` | no |
| <a name="input_task_subnet_scheme"></a> [task\_subnet\_scheme](#input\_task\_subnet\_scheme) | Subnet placement for ECS tasks. "private" (default) places tasks in private subnets. "public" places tasks in public subnets. Only respected when lb\_scheme is "public"; tasks are always private when lb\_scheme is "internal". | `string` | `"private"` | no |
| <a name="input_tcp_port"></a> [tcp\_port](#input\_tcp\_port) | NLB TCP port number. Ignored for application load balancers. | `number` | `null` | no |
| <a name="input_track_latest"></a> [track\_latest](#input\_track\_latest) | (optional) Whether should track latest ACTIVE task definition on AWS or the one created with the resource stored in state. | `bool` | `false` | no |
| <a name="input_use_sg_name_prefix"></a> [use\_sg\_name\_prefix](#input\_use\_sg\_name\_prefix) | (optional) Treat `load_balancer_sg_name` and `service_sg_name` as name prefixes, letting AWS append a unique suffix. Set to false to give the security groups those exact names — needed to adopt security groups that already exist under a fixed name, since a security group cannot switch between a generated and a fixed name without being replaced. | `bool` | `true` | no |
| <a name="input_use_xray_sidecar"></a> [use\_xray\_sidecar](#input\_use\_xray\_sidecar) | (optional) if set to null, will use the sidecar to trace the task if envoy is used, as that automatically implements tracing configs. | `bool` | `null` | no |
| <a name="input_virtual_gateway"></a> [virtual\_gateway](#input\_virtual\_gateway) | (optional) the name of the virtual gateway associated with this task definition. If null, ignored | `string` | `null` | no |
| <a name="input_virtual_node"></a> [virtual\_node](#input\_virtual\_node) | (optional) the name of the virtual node associated with this task definition. Ignored if virtual\_gateway set. If null, ignored | `string` | `null` | no |
| <a name="input_virtual_node_cidr_blocks"></a> [virtual\_node\_cidr\_blocks](#input\_virtual\_node\_cidr\_blocks) | CIDR blocks allowed to connect directly to the ECS task (App Mesh virtual node). Empty by default — only set for AppMesh/service mesh use cases. | `list(string)` | `[]` | no |
| <a name="input_vpc_id"></a> [vpc\_id](#input\_vpc\_id) | VPC ID. If null, one will be looked up based on environment tag. | `string` | `null` | no |
| <a name="input_waf_tier"></a> [waf\_tier](#input\_waf\_tier) | WAF tier classification tag value, written to the pbs:waf-tier tag. One of protected or read-only. Applied after var.tags, so it cannot be overridden through them. | `string` | `"protected"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_arn"></a> [arn](#output\_arn) | ARN of the service |
| <a name="output_cluster"></a> [cluster](#output\_cluster) | Cluster this service is associated with |
| <a name="output_container_name"></a> [container\_name](#output\_container\_name) | Name of the main container used by this service |
| <a name="output_domain_name"></a> [domain\_name](#output\_domain\_name) | One domain name that will resolve to this service. Might not be a valid alias. |
| <a name="output_extra_http_listener_rule_arns"></a> [extra\_http\_listener\_rule\_arns](#output\_extra\_http\_listener\_rule\_arns) | ARNs of the extra HTTP listener rules created |
| <a name="output_extra_https_listener_rule_arns"></a> [extra\_https\_listener\_rule\_arns](#output\_extra\_https\_listener\_rule\_arns) | ARNs of the extra HTTPS listener rules created |
| <a name="output_http_listener_arn"></a> [http\_listener\_arn](#output\_http\_listener\_arn) | ARN of the HTTP listener. Useful when adding extra listener rules to the listener. |
| <a name="output_https_listener_arn"></a> [https\_listener\_arn](#output\_https\_listener\_arn) | ARN of the HTTPS listener. Useful when adding extra ACM certificates or listener rules to the listener. |
| <a name="output_iam_task_role_arn"></a> [iam\_task\_role\_arn](#output\_iam\_task\_role\_arn) | IAM role ARN associated with a task defition, if task defition is created by the ecs service module |
| <a name="output_image_tag"></a> [image\_tag](#output\_image\_tag) | Tag of the image used by this service |
| <a name="output_lb_arn"></a> [lb\_arn](#output\_lb\_arn) | Load balancer ARN |
| <a name="output_lb_arn_suffix"></a> [lb\_arn\_suffix](#output\_lb\_arn\_suffix) | ARN suffix of the load balancer, in the form CloudWatch's LoadBalancer dimension expects |
| <a name="output_lb_dns_name"></a> [lb\_dns\_name](#output\_lb\_dns\_name) | Load balancer DNS Name |
| <a name="output_lb_sg"></a> [lb\_sg](#output\_lb\_sg) | Load balancer security group |
| <a name="output_lb_zone_id"></a> [lb\_zone\_id](#output\_lb\_zone\_id) | Load balancer Zone Id |
| <a name="output_name"></a> [name](#output\_name) | Name of the service |
| <a name="output_service_id"></a> [service\_id](#output\_service\_id) | CloudMap Service ID |
| <a name="output_service_sg"></a> [service\_sg](#output\_service\_sg) | Service security group |
| <a name="output_subnets"></a> [subnets](#output\_subnets) | Subnets used by this service |
| <a name="output_target_group_arn"></a> [target\_group\_arn](#output\_target\_group\_arn) | ARN of the target group, if this module created one |
| <a name="output_target_group_arn_suffix"></a> [target\_group\_arn\_suffix](#output\_target\_group\_arn\_suffix) | ARN suffix of the target group, in the form CloudWatch's TargetGroup dimension expects |
| <a name="output_task_def_arn"></a> [task\_def\_arn](#output\_task\_def\_arn) | Current task definition ARN used by this service |
| <a name="output_task_family"></a> [task\_family](#output\_task\_family) | Current task family used by this service |
