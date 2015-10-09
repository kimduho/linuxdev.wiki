# Key Management
* [Key Manager](https://wiki.openstack.org/wiki/KeyManager)
* OpenStack Key API:
```
    create <authorization-token>
        Key manager will create a random key and save the same, and return a tuple  <key-id, key-string>
        The communication between requester and key-manager should be secure to ensure that the key is not compromised.

    get <key-id>   <authorization-token>

    put <key-id> <encrypted-key-string> <authorization-token>

    delete<key-id> <authorization-token>

    update<key-id> <authorization-token>
```
* [OpenStack Key Manager](https://wiki.openstack.org/wiki/KeyManager) Architecture
![Key Manager](https://wiki.openstack.org/w/images/a/aa/Key-manager.JPG)
![Key Creation and Storage](https://wiki.openstack.org/w/images/f/f7/Service_KeyManager_Internals.JPG)
![Key Encryption Flow](https://wiki.openstack.org/w/images/f/fc/Key-manager-put-example.JPG)
![Key Decryption Flow](https://wiki.openstack.org/w/images/8/8d/Get_encrypted_flow.JPG)
