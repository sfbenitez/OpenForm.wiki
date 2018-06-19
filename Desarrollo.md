# Proveedores
## Amazon Web Services

He podido estudiar los principales servicios que ofrece el principal proveedor de nube pública. He comprobado el soporte que ofrece *Terraform* a un gran número de servicios de este proveedor, como son los siguientes:
* [EC2](https://aws.amazon.com/es/ec2/)
* [EBS](https://aws.amazon.com/es/ebs/)
* [VPC](https://aws.amazon.com/es/vpc/)
* [IAM](https://aws.amazon.com/es/iam/)
* [Route53](https://aws.amazon.com/es/route53/)

Actualmente a traves de OpenForm, podremos incorporar a nuestro plan Terraform los siguientes servicios de AWS:
* **EC2**
* **EBS**
* **VPC**

## OpenStack

Tras dos años de experiencia con OpenStack, conozco bien los principales elementos de este proveedor de nube privada, y me ha resultado un poco más fácil incorporar estos servicios con OpenForm.

Servicios soportados por OpenForm de este proveedor:
* [**Nova**](https://docs.openstack.org/nova/latest/)
* [**Neutron**](https://docs.openstack.org/neutron/latest/)
* [**Cinder**](https://docs.openstack.org/cinder/latest/)

## Google Cloud Platform
Este proveedor tengo pendiente de estudiarlo. Por ahora OpenForm no ofrece soporte a los servicios de GCP.

# Funcionamiento de la aplicación

En esta aplicación me he centrado en aprender los puntos fuertes del framework Django, como son los modelos, la zona de administración, los formularios.

# Modelos

Los modelos es la forma de indicar, como tratará los datos Django en una base de datos. Uno de los factores más importantes de la aplicación. Los modelos de este proyecto se encuentran en el fichero [models.py](https://github.com/sfbenitez/OpenForm/blob/master/openform/openform/models.py).

Actualmente el proyecto tiene la siguiente estructura de modelos:
<pre>

├───  Administración de usuarios
│      ├─── class OpenFormUserManager(BaseUserManager)
│      └─── class OpenFormUser(AbstractBaseUser, PermissionsMixin)
├───  Proveedores
│      └─── class provider(models.Model)
├───  Terraform Plan
│      └─── class plan(models.Model)
├───  Credenciales
│      └─── class credentials(models.Model)
│            ├─── class credential_type(models.Model)
│            ├─── class aws_credential(credential_type)
│            └─── class os_credential(credential_type)
├───  Instancias
│      └─── class instance(models.Model)
│            ├─── class aws_instance(instance)
│            └─── class os_instance(instance)
├───  Networks
│      └─── class network(models.Model)
│            ├─── class aws_vpc(network)
│            └─── class os_network(network)
├───  Imágenes
│      └─── class instance_image(models.Model)
│            ├─── class aws_ami(instance_image)
│            └─── class os_image(instance_image)
└───  Flavors
      └─── class flavor(models.Model)
            ├───class aws_instance_type(flavor)
            └───class os_flavor(flavor)
</pre>

# Zona de Administración

En cuanto a los modelos de la zona de administración, es una de las cosas que más me ha sorprendido lo bien que funciona. Los modelos de la zona de administración del proyecto se encuentran en el fichero [admins.py]:(https://github.com/sfbenitez/OpenForm/blob/master/openform/openform/admin.py).


