### Только под debian т.к. sudo

https://docs.ansible.com/ansible/latest/collections/ansible/builtin/user_module.html

```yml
tasks:
    - name: Creating user "test" with admin access
      user: 
        name: test
        shell: /bin/bash
        # mkpasswd mkpasswd --method=SHA-512 <password>
        password: $6$HWFhq3KmmBnoG$Q.fW8sjTJe2GOR8Vf/B93PqRgwZ/VjNiX57fe5Je4X6G4j80RlhX21eyxqS2/pmFW7iqPnXuQK8eRjn3f/Xdn.
        groups: sudo
        append: yes
```