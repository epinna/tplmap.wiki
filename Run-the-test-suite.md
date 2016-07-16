Tplmap comes along with a suit of scripts to help running the tool against the template engines supported by the exploitation tools. The testing scripts below raise vulnerable web services which can be used to test the tool manually in addition to the standard automatic testing. 

```
$ cd ./tests/
$ ls run_*.sh
run_channel_test.sh 
run_java_tests.sh   
run_node_tests.sh   
run_php_tests.sh    
run_python_tests.sh
```

Manual testing
--------------

Run the script related to the selected vulnerable environment. See below the execution of `run_node_tests.sh` to run a nodejs web service running vulnerable code on Jade template engine.

```
$ ./run_node_tests.sh
Starting web server. Press ctrl-C to quit. Run with --test to run automated tests.
Exposed testing APIs:

http://localhost:15004/jade?inj=*
```

Open a new tab and run Tplmap against the vulnerable endpoint.

```
$ ./tplmap.py -u 'http://localhost:15004/jade?inj=*'
[+] Tplmap 0.1b
    Automatic Server-Side Template Injection Detection and Exploitation Tool

[+] Found placeholder in GET parameter 'inj'
...
[+] Jade plugin is testing reflection on text context with tag \n= *\n
[+] Jade plugin has confirmed injection with tag '\n= *\n'
[+] Tplmap identified the following injection point:

  Engine: Jade
  Template: \n= *\n
  Context: text
  OS: darwin
  Capabilities:
    Code evaluation: yes, javascript code
    OS command execution: yes
    File write: yes
    File read: yes

[+] Rerun tplmap providing one of the following options:
    --os-cmd or --os-shell to access the underlying operating system
    --upload LOCAL REMOTE to upload files to the server
    --download REMOTE LOCAL to download remote files
```

Run the suggested options to exploit the vulnerable endpoint. Use the other scripts to raise similar environments for different web services in Java, Python, and PHP.

Automatic testing
-----------------

The automatic test can be run using the same scripts with the `--test` options. Please note the automating testing output is stuffed with verbose web service errors caused by the detection. The result of the automated tests can be seen by the the test summary printed by Python unittest as in the example below.

```
$ ./run_php_tests.sh --test
...
...
...
...
----------------------------------------------------------------------
Ran 12 tests in 18.206s

OK
$
```



