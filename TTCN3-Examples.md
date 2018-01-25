# The most simple test with standard input/output

In the following example the standard input and output is used as an artificial network device:
1. sending out a test messages -> printing out to the standard output
2. expecting a response message from standard input (this will be the system’s response)
3. evaluating the response message and set verdict</li>

## Prerequisites

1. Please install TITAN first. You can find the installation guide in the <a href="https://www.eclipse.org/downloads/download.php?file=/titan/TitanDocuments_6_2_0.zip" target="new">TITAN documentation package</a>.

2. Create your project folder [example1] and create the following subdirectories:

```bash
> mkdir example1      # project folder
> cd example1         
> mkdir bin           # build folder (TITAN generates c++ and binary files here)
> mkdir src           # source code folder              
```

3. Download or clone standard input/output TITAN port <a href="https://github.com/eclipse/titan.TestPorts.STDINOUTmsg" target="new">implementation</a>

```bash
> cd src
> git clone https://github.com/eclipse/titan.TestPorts.STDINOUTmsg.git
```

4. In order to use this TITAN port implementation, we need to place all corresponding files into the same folder (building folder). We can perform it with links:

```bash
> cd ../bin
> ln -s ../src/titan.TestPorts.STDINOUTmsg/src/STDINOUTmsg_PortType.ttcn  # port type definition
> ln -s ../src/titan.TestPorts.STDINOUTmsg/src/STDINOUTmsg_PT.hh          # additional h ans c files
> ln -s ../src/titan.TestPorts.STDINOUTmsg/src/STDINOUTmsg_PT.cc
```

## Testfile

Now, you can start your favoured text editor and create you first TTCN3 files with the following content:

```ttcn
module StdTest
{
    import from STDINOUTmsg_PortType all;       // importing SRD port type definitions

    type component testComponent                // create a simple test component
    {
        port STDINOUTmsg_PT testPort;           // with STDINOUTmsg_PT port type
    }

    testcase TC_1() runs on testComponent       // define a testcase usint testComponent
    {
        map(mtc:testPort, system:testPort);     // mapping MTC's port to system's port

        testPort.send("test_message");           // sending out a message "testMessage"

        alt                                     // check possible answers and evaluate them
        {
            [] testPort.receive("good_reply_message")         
            {
                setverdict(pass);
            }
            [] testPort.receive("bad_reply_message")
            {
                setverdict(fail);
            }
        }
    }

    control
    {
        execute(TC_1());
    }
}
```

Save the file as <code>StdTest.ttcn</code> to your <code>src</code> folder and create a symbolic link also
```bash
> ln -s ../src/StdTest.ttcn
```

## Building

First generate the <code>Makefile</code> with TITAN (-s: single mode, -e name of the binary, -f overwrite existing MakeFile)

```bash
> makefilegen -s -f -e StdTest *.ttcn *.hh *.cc
Generating Makefile skeleton...
Makefile skeleton was generated.
```
Now you can build your code...

```bash
> make
/home/ekrigul/TTCN3/titan.core/Install/bin/compiler -L  \
	STDINOUTmsg_PortType.ttcn StdTest.ttcn  - STDINOUTmsg_PortType.ttcn StdTest.ttcn
Notify: Parsing TTCN-3 module `STDINOUTmsg_PortType.ttcn'...
Notify: Parsing TTCN-3 module `StdTest.ttcn'...
Notify: Checking modules...
Notify: Generating code...
Notify: File `STDINOUTmsg_PortType.hh' was generated.
Notify: File `STDINOUTmsg_PortType.cc' was generated.
Notify: File `StdTest.hh' was generated.
Notify: File `StdTest.cc' was generated.
Notify: 4 files were updated.
touch compile
g++  -c -DLINUX -I/home/ekrigul/TTCN3/titan.core/Install/include -Wall   -o STDINOUTmsg_PortType.o STDINOUTmsg_PortType.cc
g++  -c -DLINUX -I/home/ekrigul/TTCN3/titan.core/Install/include -Wall   -o StdTest.o StdTest.cc
g++  -c -DLINUX -I/home/ekrigul/TTCN3/titan.core/Install/include -Wall   -o STDINOUTmsg_PT.o STDINOUTmsg_PT.cc
if g++   -o StdTest STDINOUTmsg_PortType.o StdTest.o STDINOUTmsg_PT.o \
	-L/home/ekrigul/TTCN3/titan.core/Install/lib -lttcn3 \
	-L/home/ekrigul/TTCN3/titan.core/Install/lib -lcrypto \
	-L/home/ekrigul/TTCN3/titan.core/Install/lib -lxml2 -lpthread -lrt; \
	then : ; else /home/ekrigul/TTCN3/titan.core/Install/bin/titanver STDINOUTmsg_PortType.o StdTest.o STDINOUTmsg_PT.o; exit 1; fi
```
... and run it

```bash
> ./StdTest
TTCN-3 Test Executor (single mode), version CRL 113 200/6 R2A
Execution of control part in module StdTest started.
Test case TC_1 started.
test_message
```

As you can see TC_1 has been started and it sent the "test_message" message to the standard input. Now TTCN is waiting for the response message, so you can write it into the console...
If you send a "good_reply_message" message back then the verdict will be _pass_

```bash
> ./StdTest 
TTCN-3 Test Executor (single mode), version CRL 113 200/6 R2A
Execution of control part in module StdTest started.
Test case TC_1 started.
test_message
```

and of course it is _fail_ in case of "bad_reply_message"

```bash
bad_reply_message
Test case TC_1 finished. Verdict: fail
Execution of control part in module StdTest finished.
Verdict statistics: 0 none (0.00 %), 0 pass (0.00 %), 0 inconc (0.00 %), 1 fail (100.00 %), 0 error (0.00 %).
Test execution summary: 1 test case was executed. Overall verdict: fail
```

# The raw encoder

One of the most powerful feature of the TTCN is the very flexible and easy to use encoder and decoder functionality. 

## Ethernet header

The Ethernet header has the following fields:
* Destination MAC address, 6 octets
* Source MAC address, 6 octets
* Ethernet type, 2 octets

First, define these limited length octetstrings:
```ttcn
type octetstring oct2 with  { variant "FIELDLENGTH(2)" };   // 2 length octetstring
type octetstring oct6 with  { variant "FIELDLENGTH(6)" };   // 6 lenght octetstring
```
