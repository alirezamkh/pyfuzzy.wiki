# Overview
An adaptive neuro-fuzzy inference system or adaptive network-based fuzzy inference system (ANFIS) is a kind of artificial neural network that is based on Takagi–Sugeno fuzzy inference system.

![ANFIS_NETWORK](https://res.mdpi.com/information/information-06-00300/article_deploy/html/images/information-06-00300-g001-1024.png)

# Description
ANFIS has 5 layer that on each layer we preform Takagi–Sugeno fuzzy inference system. at first layer calculate input as x or y with specific fuzzy membership function and base on rules , after that weight multiply with output of membership function.
this is our first weights that need to train. after that on layer two and three weights calculate per rule and in layer four they are concatenate with new parameters that initiate final value. here we have second type of weights that need to train.

# Train Scenario
we have two type of parameters that need to train , parameters on layer one is our first type. they are update by Gradient Descent steps base on some learning rate and on several epochs weights update immediately. 
parameters on layer two updates base on calculate pseudo-inverse between parameters on layer one and real outputs.

# Syntax
`ANFIS([Learning-rate],[Epochs],[Draw Error Plot])`

`ANFIS_OBJ.dataset_prepare([Dataset_path],[Input_dim])`

`ANFIS_OBJ.membership_pattern([Membership function],[Param])`

`ERROR , CONVERGE = ANFIS_OBJ.train([Error mode],[Converge Value])`

# Sample
`anfis = ANFIS(10e-3 , 5 , True)`

`anfis.dataset_prepare("trainset.txt",2)`

`anfis.membership_pattern("gaussmf",[0.,1.])`

`anfis.train("mse",10e-5)`