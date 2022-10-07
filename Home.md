Welcome to the coverpoints wiki!
# Coverpoints
A covergroup can contain one or more coverpoints. Coverpoints specifies only integral value or integral expression. The coverpoint can be evaluated when covergroup is sampled. It can be optionally labeled with semicolon ':'. If coverpoint is labeled then system verilog gives the name of the coverpoint. Each coverpoint will have bins. Bins are automatically created by the simulator or explicitly defined.

**syntax:**<br/>
// without label name //<br/>
`covergroup covergroup_name;`<br/>
  `coverpoint: variable_name;`<br/>
`endgroup`

// with label name//<br/>
`covergroup covergroup_name;`<br/>
`label_name: coverpoint: variable _name;`<br/>
`endgroup`

**Coverpoints can be specified in various ways:**

* [coverpoints using value](https://github.com/gopalvamsi09/coverpoints/wiki#coverpoints-using-value)
* [coverpoints using expression](https://github.com/gopalvamsi09/coverpoints/wiki#coverpoints-using-expression)
* [coverpoints using function return value](https://github.com/gopalvamsi09/coverpoints/wiki#coverpoints-using-function-return-value)
* [coverpoints using part select](https://github.com/gopalvamsi09/coverpoints/wiki#coverpoints-using-part-select)

# coverpoints using value<br/>
**syntax:**
`cover_value: coverpoint:value_name;`

**code snippet:**

              bit [3:0] a;
              bit [3:0] arr[4]='{2,5,0,12};

              covergroup cg; //creating covergroup cg
                 a1:coverpoint a; //declaring coverpoint a1
              endgroup
 
              cg cg_inst; //instantiating covergroup cg 
 
              initial begin
                 cg_inst = new();
                 foreach(arr[i]) begin
                     a=arr[i]; //assigning array values to a
                     cg_inst.sample(); //sampling the covergroup cg
                     $display("a=%d coverage %%=%0.2f",a,cg_inst.get_inst_coverage());
                 end
              end
Here in the covergroup 'cg' coverpoint a1 is specified with the value 'a'.The value of 'a' is assigned each time by the array 'arr'. 'a' is the 4 bit number, so there are 16 possible values for 'a'.

**Output:**



![imageedit_1_3441847334](https://user-images.githubusercontent.com/113415528/193735925-7fa3a14d-6ca5-4904-bf64-7afd91257722.png)



                            Fig 1: Output for coverpoint using values.

![imageedit_4_6832207354](https://user-images.githubusercontent.com/113415528/193736439-1a5085bc-0ff4-4bd1-b9b7-6f864fed0b19.png)





                           Fig 2: Coverage report ucdb file          

**Git lab code link:**

**Git lab output link:**

In above example, for 1st iteration one value is covered so coverage percentage is equal to (1/16)*100=6.25%. In 2nd iteration the value of 'a' is covered with two values so coverage percentage will be (2/16)*100=12.5%. In 3rd iteration the value of 'a' is covered with three values so coverage percentage will be (3/16)*100=18.75%. In 4th iteration the value of 'a' is covered with four values so coverage percentage will be (4/16)*100=25%. Here bins are not specified so the system verilog automatically created bins 'auto bins' for the coverpoint. If same value is occurred more than once then system Verilog considered as it was covered and doesn't count on next time, it just ignored. 

# coverpoints using expression<br/>
**syntax:**
`cover_exp: coverpoint:expression;`

In coverpoints, the coverpoint can be specified with the integral arithmetic expression.

**Code snippet**:

```
   bit [1:0] a;
   bit [2:0] b;

covergroup cg; //created covergroup cg
  a1:coverpoint a; //declaring coverpoint a1
  b1:coverpoint b; //declaring coverpoint b1
  axb:coverpoint a*b; //declaring coverpoint axb
endgroup:cg

cg cg_inst; //covergroup instantiating

initial begin
  cg_inst = new();

  repeat(10) begin
    a=$random; //assigning random values to a
    b=$random; //assigning random values to b
    cg_inst.sample(); //sampling the covergroup cg
    $display("a=%d b=%d axb=%d coverage %%=%0.2f",a,b,a*b,cg_inst.get_inst_coverage());
  end
end
```
Here the coverpoint axb is specified using the arithmetic expression. The coverpoint axb is calculated and the number of bits for a x b is equal to the maximum of number of bits of a & b.

**Output:**

![imageedit_5_8366420681](https://user-images.githubusercontent.com/113415528/193751135-55957e88-7e19-47b3-91ad-948419a919f0.png)




                          Fig 3 : Output for coverpoint using expression

![imageedit_6_3658649964](https://user-images.githubusercontent.com/113415528/193751167-3ecac444-e941-485d-ad73-1048c02ccad3.png)


                         Fig 4 : Coverage report

**Git lab code link:**

**Git lab output link:**

Here 'a' has 2 bits and 'b' has 3 bits, therefore a x b is 3 bit number. So, for a x b there will be 2^3=8 automatic bins are created. If a x b has more than 3 bits it considered only 3 bits from LSB. Therefore in coverage report the automatic bins for a x b is 8 and one is uncovered. The coverage percentage of a,b and a x b are 75, 87.5 and 87.5 respectively, so total coverage percentage will be the average of individual coverages i.e., 83.3%.

# coverpoints using function return value

Coverpoints can be specified using function call and return type must be integral value.

**syntax:**
`cover_func:coverpoint func_call();`

**code snippet:**

```
function bit[3:0] sum(int a, int b); //declaring function
  int c;
  c=a+b;
  return c; //returning the sum value
endfunction

module func_return_value();
class val; //declaring class val
  randc bit [1:0]a;
  randc bit [1:0]b;
endclass

int addition;

covergroup cg; //created covergroup cg
  a: coverpoint v.a;
  b: coverpoint v.b;
  func: coverpoint sum(v.a,v.b); //called the function in covergroup
endgroup

val v;
cg cg_inst; //instatiated covergroup cg

initial begin
  v=new();
  cg_inst=new();

  repeat(5) begin
    void'(v.randomize()); //randomizing the class variables

    addition=sum(v.a,v.b); //storing function return value in addition variable
    cg_inst.sample(); //sampling the covergreoup cg
    $display("a = %d, b = %d; add = %d",v.a,v.b,addition);
    $display("\tcoverage %%=%0.2f",cg_inst.get_inst_coverage());
  end
end
```
Here the function func is calling inside the covergroup whenever the covergroup is sampled and then calculates the coverage percentage of the coverpoint func.

**output:**



![imageedit_7_3629398804](https://user-images.githubusercontent.com/113415528/193778745-c13c51eb-f157-4ff6-8a29-d3b4abbb0b5f.png)

                        Fig 5: output for coverpoint using function call.




![imageedit_8_7492486063](https://user-images.githubusercontent.com/113415528/193780375-14357b05-1f85-45a6-a0eb-2f2a7b0ebc87.png)

                       Fig 6: coverage report

In this example the coverpoint is specified using the function call sum(). The return value of the function has 4 bits, therefore the maximum number of possible values will be 2^4=16.The coverpoint func will calculate the coverage percentage of the function call whenever covergroup is sampled.

# coverpoints using part select

coverpoints can be specified by selecting part of the variable like addr[31:4].

**syntax:**
`cover_part: coverpoint addr[31:4];`

**code snippet:**
```
bit [2:0] a;

covergroup cg; //created covergroup cg
  a1:coverpoint a[1:0]; //declaring coverpoint a1 with 'a' has 2 bits from LSB
  a2:coverpoint a[0];  //declaring coverpoint a2 only with LSB
  a3:coverpoint a[2:1]; //declaring coverpoint a3 with 'a' has 2 bits from MSB
endgroup

cg cg_inst; //covergroup cg instance

initial begin
  cg_inst=new();
  for(int i=0;i<5;i++) begin
    a=$random; //assigining random values to a
    cg_inst.sample(); //sampling the covergroup
    $display("a=%d a1=%b a2=%b a3=%b",a,a[1:0],a[0],a[2:1]);
    $display("\tcoverage %%=%0.2f",cg_inst.get_coverage());
  end
end
```

In part select we can check the coverage of the selected part of the variable. Based on the number of bits selected there are 2^n auto bins are created and checks the coverage of the 2^n possible values.

**output:**



![imageedit_9_2213154795](https://user-images.githubusercontent.com/113415528/193787111-04e53f44-e330-4720-b41c-a1c56f97cf60.png)

                        Fig 7: output for coverpoint using part select



![imageedit_10_6863213851](https://user-images.githubusercontent.com/113415528/193787632-371ac42b-b3eb-44dd-8e4e-d165147aaaa1.png)

                        Fig 8: coverage report for part select


In coverpoint a1, the bits are selected the last 2 bits of 'a' from LSB. So for coverpoint a1 has 2^2=4 possible values. For coverpoint a2, the a[0] bit is selected, therefore a2 has 2^1=2 possible values. For coverpoint a3, the 2 bits are selected from the MSB, therefore it has 4 possible values. Based on the values covered by each covergroup the coverage percentage will be calulated.

