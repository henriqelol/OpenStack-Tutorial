# Componentes do OpenStack

O OpenStack não é um programa só: é um conjunto de serviços, cada um responsável por uma parte da nuvem, que conversam
entre si por APIs. Você não precisa de todos; uma nuvem mínima funcional usa Keystone, Glance, Nova e Neutron.

| Serviço | Projeto | O que faz | Equivalente na AWS |
| --- | --- | --- | --- |
| Identidade | [Keystone](Keystone.md) | Autenticação, projetos, usuários e o catálogo de serviços | IAM |
| Imagens | [Glance](Glance.md) | Guarda e entrega as imagens de disco usadas para criar VMs | AMI |
| Computação | [Nova](Nova.md) | Cria e gerencia as máquinas virtuais (instâncias) | EC2 |
| Rede | [Neutron](Neutron.md) | Redes, sub-redes, roteadores, IPs flutuantes e grupos de segurança | VPC |
| Armazenamento em bloco | [Cinder](Cinder.md) | Volumes persistentes que podem ser anexados às instâncias | EBS |
| Armazenamento de objetos | [Swift](Swift.md) | Containers e objetos acessados por API | S3 |
| Orquestração | [Heat](Heat.md) | Sobe pilhas inteiras de recursos a partir de um template | CloudFormation |
| Dashboard | [Horizon](Horizon.md) | Interface web para todos os serviços acima | Console |

## Como eles se conectam ao criar uma VM

```mermaid
sequenceDiagram
    participant U as Usuário
    participant K as Keystone
    participant N as Nova
    participant G as Glance
    participant Ne as Neutron
    participant C as Cinder
    U->>K: autentica e recebe um token
    U->>N: cria instância (imagem, flavor, rede)
    N->>G: busca a imagem
    N->>Ne: pede porta e IP na rede
    N-->>C: (opcional) anexa volume
    N-->>U: instância ACTIVE
```

A lista completa de projetos está no
[navegador de componentes](https://www.openstack.org/software/project-navigator/openstack-components#openstack-services).
