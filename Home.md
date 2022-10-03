Welcome to the coverpoints wiki!
# Coverpoints
A covergroup can contain one or more coverpoints. Coverpoints specifies only integral value or integral expression. The coverpoint can be evaluated when covergroup is sampled. It can be optionally labeled with semicolon ':'. If coverpoint is labeled then system verilog gives the name of the coverpoint.

syntax:<br/>
// without label //<br/>
`covergroup cg;`<br/>
`coverpoint: var1;`<br/>
`endgroup`

// with label //<br/>
`covergroup cg;`<br/>
`label: coverpoint: var1;`<br/>
`endgroup`

Coverpoints can be specified in various ways:

* [coverpoints using value](https://github.com/gopalvamsi09/coverpoints/wiki/Home/_edit#coverpoints-using-value)
* coverpoints using expression
* coverpoints using function return value

# coverpoints using value

Example:

              bit [3:0] a;
              bit [3:0] arr[4]='{2,5,0,12};

              covergroup cg;
                 a1:coverpoint a;
              endgroup
 
              cg cg_inst;
 
              initial begin
                 cg_inst = new();
                 foreach(arr[i]) begin
                     a=arr[i];
                     cg_inst.sample();
                     $display("a=%d coverage %%=%0.2f",a,cg_inst.get_inst_coverage());
                 end
              end
Here in the covergroup 'cg' coverpoint a1 is specified with the value 'a'.

Output:



