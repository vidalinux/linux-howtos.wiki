download latest arch cloud image:
 wget https://linuximages.de/openstack/arch/arch-openstack-LATEST-image-bootstrap.qcow2
resize image:
 cp arch-openstack-LATEST-image-bootstrap.qcow2 arch-openstack-LATEST-image-bootstrap_100G.qcow2
 qemu-img resize arch-openstack-LATEST-image-bootstrap_100G.qcow2 +99G