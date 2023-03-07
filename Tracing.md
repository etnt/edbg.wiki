The function `edbg:fstart/2` takes one argument containing the
list of modules we want to trace, and a second argument containing
various options. The trace output will be stored on file.

So in the example below we want to trace on three modules
(yaws_server,yaws,yaws_config) from the Yaws webserver.
With the `max_msgs` option we restrict the allowed number
of trace messages to 10000.

    1> edbg:fstart([yaws_server,yaws,yaws_config],[{max_msgs,10000}]).
    ok

Now run some traffic toward yaws and when done, stop the tracing:

    2> edbg:fstop().
    ok

Here we rely on using the default filename for storing the
trace output, hence we don't have to specify it here when
loading the trace info to be displayed.

    3> edbg:file().

    (h)elp (a)t [<N>] (d)own (u)p (t)op (b)ottom
    (s)how <N> [<ArgN>] (r)etval <N> ra(w) <N>
    (pr)etty print record <N> <ArgN>
    (f)ind <M>:<Fx> [<ArgN> <ArgVal>] | <RetVal>
    (p)agesize <N> (q)uit
    
As can be seen, we first get a compact help text showing
what commands we can use. We then get the beginning of
the trace output. Each line is prefixed with a number
that we use for reference. The indentation shows the 
depth of the call chain. Beware of the process identifier
which shows which process that were executing a particular
function call.
    
     0: <0.255.0> yaws_server:gserv_loop/4
     1:  <0.258.0> yaws_server:gserv_loop/4
     2:   <0.233.0> yaws:month/1
     4:   <0.259.0> yaws_server:peername/2
     6:   <0.258.0> yaws_server:close_accepted_if_max/2
     8:   <0.258.0> yaws_server:acceptor/1
    10:   <0.258.0> yaws_server:gserv_loop/4
    11:    <0.281.0> yaws_server:acceptor0/2
    12:     <0.281.0> yaws_server:do_accept/1
    13:      <0.259.0> yaws_server:aloop/4
    14:       <0.259.0> yaws_server:init_db/0
    16:       <0.259.0> yaws:http_get_headers/2
    17:        <0.259.0> yaws:do_http_get_headers/2
    18:         <0.259.0> yaws:http_recv_request/2
    19:          <0.259.0> yaws:setopts/3
    tlist>

As you can see, we get pretty output where we can follow the
chain of execution without drowning in output which would be
the case if we should have displayed the contents of all the
arguments to the functions.

Instead, we can now inspect a particular call of interest (line 4).
We use the `(s)how` command to display the function clause
heads in order to help us decide which argument to inspect.

    tlist> s 4
 
    Call: yaws_server:peername/2
    -----------------------------------
 
    peername(CliSock, ssl) ->
 
    peername(CliSock, nossl) ->
 
    -----------------------------------

To show what the second argument contained, we add `2` to
the `show` command:

    tlist> s 4 2
 
    Call: yaws_server:peername/2 , argument 2:
    -----------------------------------
    nossl
    
Apparently it contained the atom `nossl`.

We can also see what the function returned:

    tlist> r 4
 
    Call: yaws_server:peername/2 , return value:
    -----------------------------------
    {{127,0,0,1},35871}


If we know the argument to be a record, we can pretty print it.
First we find what argument we are interested in:

    tlist> s 177
 
    Call: yaws_server:handle_request/3
    -----------------------------------
 
    handle_request(CliSock, ARG, _N)
      when is_record(ARG#arg.state, rewrite_response) ->
 
    handle_request(CliSock, ARG, N) ->
 
    -----------------------------------
    
Ok, we want to pretty print the second argument, the `#arg{}` record:

    tlist> pr 177 2
 
    Call: yaws_server:handle_request/3 , argument 2:
    -----------------------------------
    #arg{clisock = #Port<0.6886>,
         client_ip_port = {{127,0,0,1},35871},
         headers = #headers{connection = undefined,accept = "*/*",
                            host = "localhost:8008",if_modified_since = undefined,
                            if_match = undefined,if_none_match = undefined,
        ...snip...


To display (again) the function call chain, you use the `a(t)`
command. With no arguments it just re-display the trace output.
If you want to go to a particular line you just give that as
an argument. Example, go to line 10 in the example above:

    tlist> a 10
    10:   <0.258.0> yaws_server:gserv_loop/4
    11:    <0.281.0> yaws_server:acceptor0/2
    12:     <0.281.0> yaws_server:do_accept/1
    13:      <0.259.0> yaws_server:aloop/4
     ...snip...
     
To change the number of lines shown of the trace output.
Set it with the `p(age)` command. Example, display (roughly)
50 lines:

    tlist> p 50

The trace output can be huge so we can search for a particular
function call that we are interested in.
Note that it is enough to just specify a prefix of the function name:

    tlist> f yaws:decode_b
    32:           <0.537.0> yaws:decode_base64/1
    33:            <0.537.0> yaws:decode_base64/2
    34:             <0.537.0> yaws:d/1
      ...snip...

We can also search in a particular argument of a particular function call.
Here the 2'nd argument of yaws:setopts should contain 'packet_size':

    tlist> f yaws:setopts 2 packet_size
    22:         <0.537.0> yaws:setopts/3
    24:         <0.537.0> yaws:do_recv/3
    26:         <0.537.0> yaws:http_collect_headers/5
    ...snip...

    tlist> s 22 2
 
    Call: yaws:setopts/3 , argument 2:
    -----------------------------------
    [{packet,httph},{packet_size,16384}]


We can also search among the return values:

    tlist> f GET
    184:           <0.537.0> yaws:make_allow_header/1
    187:          <0.537.0> yaws_server:deliver_accumulated/1
    188:           <0.537.0> yaws:outh_get_content_encoding/0
    190:           <0.537.0> yaws:outh_set_content_encoding/1
     ...snip...

    tlist> r 184
 
    Call: yaws:make_allow_header/1 , return value:
    -----------------------------------
    ["Allow: GET, POST, OPTIONS, HEAD\r\n"]

By using the option `monotonic_ts`, we will also see the
elapsed monotonic time, in nano seconds, from the first
received trace message.


    1> edbg:fstart([yaws_server],[{max_msgs,10000},
                                  monotonic_ts]).

The trace output will now have a timestamp appended to each
function call.

    0: <0.297.0> yaws_server:peername/2 - 0
    2: <0.296.0> yaws_server:close_accepted_if_max/2 - 37276
    4: <0.296.0> yaws_server:acceptor/1 - 46436
    6: <0.296.0> yaws_server:gserv_loop/4 - 72287
    7: <0.315.0> yaws_server:acceptor0/2 - 104797
    8:  <0.315.0> yaws_server:do_accept/1 - 110475
    9: <0.297.0> yaws_server:aloop/4 - 142479

By using the option `send_receive``, we will also see sent and
received messages by any "known" pid. With "known" pid we mean
any process for which we have received any previous trace info.


    1> edbg:fstart([yaws_server],[{max_msgs,10000},
                                  send_receive]).
 
 Messages will now be shown, inlined in the output in the order
 the trace info is received. The `<<<` marker indicates an incoming
 message to a particular process and `>>>` indicates an outgoing
 message from a particular process to a (another) process. 
 
      0: <0.651.0> yaws_server:gserv_loop/4
      1:  <<< Receive(<0.651.0>)  timeout...
      2:  <0.651.0> yaws_server:gserv_loop/4
      3:   <<< Receive(<0.651.0>)  {<0.652.0>,next,{ok,...
      4: <0.652.0> yaws_server:peername/2
      6: >>> Send(<0.652.0>) -> To(<0.626.0>)  {'$gen_call',{<0.652...
      7: <<< Receive(<0.652.0>)  {#Ref<0.733272738.27...
      8: <0.652.0> yaws_server:aloop/4
      9:   <0.651.0> yaws_server:close_accepted_if_max/2
     11:   <0.651.0> yaws_server:acceptor/1
     13:   <0.651.0> yaws_server:gserv_loop/4
     
The shown messages are truncated for brevity.
We can show the full content of the message: 

     tlist> s 6

    Message sent by: <0.652.0>  to: <0.626.0>
    {'$gen_call',{<0.652.0>,#Ref<0.733272738.2716598273.214730>},get_filter}

    tlist> s 7
 
    Message received by: <0.652.0>
    {#Ref<0.733272738.2716598273.214730>,undefined}

We can toggle on/off the display of the sent and received messages
in order to get a cleaner output:

    tlist> off send_receive
    turning off display of send/receive messages

    tlist> a
      0: <0.651.0> yaws_server:gserv_loop/4
      2:  <0.651.0> yaws_server:gserv_loop/4
      4: <0.652.0> yaws_server:peername/2
      8: <0.652.0> yaws_server:aloop/4
      9:   <0.651.0> yaws_server:close_accepted_if_max/2
     11:   <0.651.0> yaws_server:acceptor/1
     13:   <0.651.0> yaws_server:gserv_loop/4

By using the option `memory`, we will also track the memory usage.
Not however that this is not a built in support from the trace functions;
instead `edbg` reads the memory of a process as soon as it receive a trace
message. This will not result in a fully accurate number, so you need
to keep that in mind. Still, it may give you some valuable hints.

    1> edbg:fstart([yaws_server],[{max_msgs,1000},memory]).

       ... snip...

     0: <0.297.0>(14016) yaws_server:peername/2
     2: <0.296.0>(21848) yaws_server:close_accepted_if_max/2
     4: <0.296.0>(21848) yaws_server:acceptor/1
     6: <0.297.0>(42624) yaws_server:aloop/4
     7: <0.296.0>(21848) yaws_server:gserv_loop/4
     8: <0.314.0>(8944) yaws_server:acceptor0/2
     9:  <0.314.0>(8944) yaws_server:do_accept/1
    10:  <0.297.0>(42624) yaws_server:init_db/0
    12:  <0.297.0>(42624) yaws_server:fix_abs_uri/2
    14:  <0.297.0>(42624) yaws_server:pick_sconf/4
    15:   <0.297.0>(42624) yaws_server:pick_sconf/3

We can toggle on/off the display of the memory output:

    tlist> off memory
    turning off display of memory usage

