# I/O Files <br>
* **Input/Output files consist of .dot files, which contain the following:**
** Initial initiation line
** Middle lines consisting of node and edge declaration and their respective weights (A (
** End line <br>

* **Input .dot files will be in standard text. Therefore, rules must be applied to capture .dot file elements and to check whether they are in a valid format. These rules include:**
** Lines for the .dot input file must be exactly matching as declared regex
** Specifically, lines must match any existing tab, space, symbols that are declared in regex
** Application operation will abort otherwise <br>

* **Regex matching includes:**
** First line must match the format (`digraph    "{NAME}" {`)
** Middle lines must match the format (`    {NODE-NAME}    [Weight=x];`
** Last line must match the format (`}`)
** Special case containing details of the graph currently will be ignored <br>

# I/O Command Line <br>



