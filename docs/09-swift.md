# Swift (Object Storage)

Swift is the OpenStack Object Storage service: a highly scalable, distributed system for storing unstructured data,
such as backups, media files and logs, accessed through an HTTP API. Data is organized in **containers**, which hold
**objects**.

## Creating a container

**Dashboard:** Project > Object Store > Containers > + Container.

![Create Container dialog](images/swift-create-container.png)

Once created, you can upload files and create folders inside the container:

![Container details](images/swift-container-details.png)

**CLI:**

```bash
openstack container create my-container
openstack container list
openstack container show my-container
```

## Uploading and downloading objects

Upload a local file. The object takes the file's name unless `--name` is given:

```bash
echo "Hello, Swift" > hello.txt
openstack object create my-container hello.txt
openstack object list my-container
```

Download it back:

```bash
openstack object save my-container hello.txt --file hello-copy.txt
```

Next: [Cinder](10-cinder.md)
