
```python
# for CDK
from constructs import Construct
from cdktf import App, TerraformStack

from thpham_cdktf_provider_openstack.provider import OpenstackProvider
from thpham_cdktf_provider_openstack.compute_instance_v2 import ComputeInstanceV2


class MyStack(TerraformStack):
    def __init__(self, scope: Construct, ns: str):
        super().__init__(scope, ns)

        OpenstackProvider(
            self, 'Openstack',
            auth_url='XXXXXXXXXXXXXXXXXXXXXXXX',
            application_credential_id='XXXXXXXX',
            application_credential_name='',
            application_credential_secret='XXXXXXXX'
        )

        ComputeInstanceV2(
            self, 'MyInstance',
            name='my-instance',
            image_name='XXXXX',
            flavor_name='XXXXX',
            availability_zone='XXXXX',
            key_pair='XXXXX',
            security_groups=['XXXXX']
        )

app = App()
MyStack(app, "openstack")

app.synth()
```