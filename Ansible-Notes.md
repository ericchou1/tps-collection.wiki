### Start Here: Contributing Code (Features or Bugfixes) for Rebase, http://docs.ansible.com/ansible/community.html#contributing-code-features-or-bugfixes
1. Join ansible-devel email list and freenode IRC #ansible-devel
2. Run unittest (make test)
3. More extensive tests, test/integration https://github.com/ansible/ansible/blob/devel/test/README.md. 
4. Use git pull --rebase
5. Use topic branches
6. Check Module Development Documentation, http://docs.ansible.com/ansible/dev_guide/developing_modules.html. 
7. 4-space indents, and Pep8-ish style
8. Use ./hacking/env-setup to setup environment, http://docs.ansible.com/ansible/dev_guide/developing_modules.html. 

### Developer Module https://public.etherpad-mozilla.org/p/ansible-testing-working-group
1. Line 121 onward for new developing_modules.html would look like [11/24/2016].
2. Line 281 for general code style, can add commends or ask questions in there [11/24/2016].

### Use Branch for development
Example: git checkout devel ; git checkout -b a10_server_axapi3 ; $EDITOR network/a10/a10_server.py ; git commit ; git push origin a10_server_axapi3

### Notes from PR https://github.com/ansible/ansible-modules-extras/pull/3239

#### Sub change suggestion https://github.com/ansible/ansible-modules-extras/pull/3239/files/2bf2872fc6a3a79de1735b74edc116b59a3b3802
1. Use "extends_documentation_fragment: a10" between Author and options per https://github.com/ansible/ansible/pull/18163
2. Because we extended common documentation options, we can removed Host, Username, Password, Write Config in options. 
3. Add RETURN section, use # if no return object. 
3. Use Full sentences in documentation
4. When mentioned IP, specify IPv4 or IPv6. 
5. Capitalize SLB, IPv4/IPv6, etc.  
6. Use full sentences.  
7. Only import modules that are used
8. Use if __name__ == "__main__" common practice for calling main() function. 
9. Can delete anything with "foo: []" in options since that is the default. 
10. Add extra newline after main() function, multiple new lines, however, will make Shippable puke. 


