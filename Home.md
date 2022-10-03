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
* [coverpoints using expression](https://github.com/gopalvamsi09/coverpoints/wiki/Home/_edit#coverpoints-using-expression)
* coverpoints using function return value
* coverpoints using part select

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




![image](https://user-images.githubusercontent.com/113415528/193570585-0533de75-a387-47f2-bb30-53294bf84895.png)

           Fig 1: Output for coverpoint using values.

![image](https://user-images.githubusercontent.com/113415528/193575980-dec3d88d-8239-464a-878b-a4b6efc075ff.png)




           Fig 2: Coverage report ucdb file          

Git lab code link:

Git lab output link:

In above example, the value of 'a' is assigned each time by the array 'arr'. 'a' is the 4 bit number, so there are 16 possible values for 'a'. For 1st iteration one value is covered so coverage percentage is equal to (1/16)*100=6.25%. In 2nd iteration the value of 'a' is covered with two values so coverage percentage will be (2/16)*100=12.5%. In 3rd iteration the value of 'a' is covered with three values so coverage percentage will be (3/16)*100=18.75%. In 4th iteration the value of 'a' is covered with four values so coverage percentage will be (4/16)*100=25%. If same value is occurred more than once then system Verilog considered as it was covered and doesn't count on next time, it just ignored. 

# coverpoints using expression