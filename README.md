<div align="center">

# ☁️ OpenStack-Tutorial

**OpenStack na prática, em português, do zero ao primeiro servidor na sua própria nuvem.**

![OpenStack](https://img.shields.io/badge/OpenStack-DevStack-ED1944?logo=openstack&logoColor=white)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-009C3B)
![Vagrant](https://img.shields.io/badge/Vagrant-VirtualBox-1868F2?logo=vagrant&logoColor=white)

</div>

---

> *Isso não é uma documentação.* São as minhas anotações de estudo, escritas de forma simples e direta, para ajudar
> quem está começando.

## 👋 Sobre

Este repositório nada mais é do que o compartilhamento do meu conhecimento sobre OpenStack, onde apresentarei com
base nos meus estudos, tutoriais e vídeos, deixando claro que este não é uma documentação, tutorial ou algo do gênero,
logo escrevo de maneira simples, direta e tentando passar alguns pontos que talvez ajudem outras pessoas.

Openstack nada mais é do que um conjunto de softwares de código aberto que permite criar e gerenciar nuvens privadas
de infraestrutura como serviço (IaaS). Uma definição para o Openstack é que ele é um emaranhado de coisas que permite
você criar e gerenciar nuvens públicas e privadas. Apesar de ter uma enorme documentação e muito conteúdo sobre,
conteúdos em português ainda são muito limitados e um tutorial por completo de como criar a sua nuvem da maneira que
você quer, não existe, assim como não existe almoço grátis.

Além da [documentação](https://docs.openstack.org/api-quick-start/) oficial e prática, essa
[playlist de vídeos](https://www.youtube.com/watch?v=deiPxC8SOZk&list=PL0zspxm7AK_DsypYjkFVEU7ZxPn5gReK) e esses dois
materiais [1](https://www.gta.ufrj.br/grad/15_1/openstack/index.html),
[2](https://www.freecodecamp.org/portuguese/news/tutorial-do-openstack-administre-sua-nuvem-privada-curso-completo/)
sobre OpenStack foram minha base de conhecimento sobre e eu super recomendo.

## 🚀 Bora começar do zero?

O que é, o que ele faz e demais coisas conceituais técnicas ~~e chatas~~, basta dar uma olhada no conceito na
[Wikipedia](https://pt.wikipedia.org/wiki/Openstack).

### Como são organizados nos servidores?

![Infraestrutura Openstack](https://www.freecodecamp.org/portuguese/news/content/images/2022/08/openstack.svg)

Já manja dos conceitos? Então Let's Go!

## 📚 Conteúdo

Siga na ordem: primeiro sobe o ambiente, depois explora cada serviço criando recursos pelo **dashboard** e pela
**linha de comando**.

| # | Tópico | O que você vai ver |
| --- | --- | --- |
| 1 | [Introdução](Conteudo/Introducao.md) | O que é o OpenStack e para que serve |
| 2 | [Instalação](Conteudo/Instalacao.md) | Ambiente de testes com DevStack, Vagrant e VirtualBox |
| 3 | [Componentes](Conteudo/Componentes.md) | Visão geral dos serviços e como eles se conversam |
| 4 | [Horizon](Conteudo/Horizon.md) | O dashboard e o mapa dos seus menus |
| 5 | [Keystone](Conteudo/Keystone.md) | Projetos, usuários, papéis e o catálogo de serviços |
| 6 | [Glance](Conteudo/Glance.md) | Imagens de disco |
| 7 | [Neutron](Conteudo/Neutron.md) | Redes, roteadores e interfaces |
| 8 | [Nova](Conteudo/Nova.md) | Grupos de segurança, chaves, flavors, instâncias e IPs flutuantes |
| 9 | [Swift](Conteudo/Swift.md) | Containers e objetos |
| 10 | [Cinder](Conteudo/Cinder.md) | Volumes e como anexá-los às instâncias |
| 11 | [Heat](Conteudo/Heat.md) | Orquestração (em construção) |

## 🗄️ Legado

Materiais mais antigos, mantidos como registro. Versões e repositórios citados podem não funcionar mais.

| Material | Época | Conteúdo |
| --- | --- | --- |
| [OpenStack Queens + Ironic](legado/openstack-queens-ironic/README.md) | 2018–2019 | Instalação manual, serviço por serviço, em VMs com Vagrant/VirtualBox (controller, compute e block), incluindo bare metal com Ironic |
| [Packstack no CentOS 7](legado/packstack-centos7/README.md) | 2019 | Instalação *all-in-one* com Packstack (Rocky) |

## 🗺️ Próximos passos

- [ ] Heat: primeiro template de orquestração
- [ ] Exemplos de ponta a ponta (subir uma aplicação web na nuvem criada)
- [ ] Atualizar a instalação para Ubuntu 22.04/24.04

## 🤝 Contribuindo

Achou um erro, um comando que mudou ou quer complementar algum tópico? Abra uma
[issue](https://github.com/henriqelol/OpenStack-Tutorial/issues) ou mande um PR. Conteúdo sobre OpenStack em português
ainda é raro, e toda ajuda conta.
