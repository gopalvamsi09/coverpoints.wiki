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

* coverpoints using value
* coverpoints using expression
* coverpoints using function return value

# coverpoints using value

Example:
