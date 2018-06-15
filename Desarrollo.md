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

# Modelos

Los modelos es la forma de indicar, como tratará los datos Django en una base de datos. Uno de los factores más importantes de la aplicación. Los modelos de este proyecto se encuentran en el fichero [models.py](https://github.com/sfbenitez/OpenForm/blob/master/openform/openform/models.py).

# Funcionamiento de la aplicación

Este apartado lo añadiré más adelante. Antes de llenar la wiki de capturas, prefiero preparar una buena demostración, que muestre todas las funcionalidades.