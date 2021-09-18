# General use guide
1. Create desired object
2. Open up FEA nodes editor
***
![](https://github.com/betwood/FEA_Node_system/blob/master/images/Location.PNG)
***
3. Create a solver node

***
![](https://github.com/betwood/FEA_Node_system/blob/master/images/Solver.PNG)
***
4. Create vertex groups for boundary conditions and where forces will be applied

***
![](https://github.com/betwood/FEA_Node_system/blob/master/images/Force.PNG)
![](https://github.com/betwood/FEA_Node_system/blob/master/images/BC.PNG)
***

5. Add a boundary condition input, force input and shape key output node  to the solver node
***
![](https://github.com/betwood/FEA_Node_system/blob/master/images/Node%20tree.PNG)
***
6. Select the Solver node and select the object to solve for and then click the update objects button

***
![](https://github.com/betwood/FEA_Node_system/blob/master/images/Node%20tree%20Updated.PNG)
***
7. Select the vertex groups that were created for Boundary conditions and Forces

***
![](https://github.com/betwood/FEA_Node_system/blob/master/images/Node%20tree%20Vertex%20Groups.PNG)
***
8. Select the Shape key output and press the solve button (switch to object mode)

***
![](https://github.com/betwood/FEA_Node_system/blob/master/images/Node%20tree%20Solve.PNG)
***
9. View result by switching shape key

***
![](https://github.com/betwood/FEA_Node_system/blob/master/images/tutorial%20result.PNG)

# troubleshooting
* Make sure object is updated
* With some solvers (mainly truss) there is an issue of the elements not being stable resulting in a singular matrix
* Not creating boundary conditions can also result in a singular matrix (https://feaforall.com/what-is-a-singularity/)
* Solving from edit mode doesn't work (needs to be fixed)
* For Node connections blue sockets are matrix sockets and are specific so the names of the sockets need to match