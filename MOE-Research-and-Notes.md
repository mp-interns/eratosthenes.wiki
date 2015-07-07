###MOE Workflow

    1 Build Gaussian Process (GP) with points sampled so far
    2 Optimize covariance hyperparameters of GP
    3 Find points of highest Expected Improvement (EI)
    4 Return optimal next best points to sample

###Inputs

The input to MOE is some set of historical parameters sampled {x⃗ 1,…,x⃗ n} and their associated function valuations {f(x⃗ 1),…,f(x⃗ n)}. The evaluations may require A/B testing, an map reduce job or some other expensive or time consuming process. MOE will never need to evaluate f, it only takes the outputs you provide and suggests new optimal inputs to test/evaluate.

###Objective Function

The objective function is the function f that we are trying to minimize/maximize over some set of Parameters.

argmaxx⃗ ∈ℝd f(x⃗ )f:ℝd→ℝ

The objective function is considered a black box (http://en.wikipedia.org/wiki/Black_box) function. We require no internal knowledge or access to the function. In fact it can potentially be non-convex, non-differentiable or non-continuous. Furthermore, we assume that evaluating the function, f, is expensive and we need to find the best set of parameters/inputs x⃗  with as few function evaluations as possible.
- this seems like it is the computation of the elastic tensor/bulk modulus/poisson's ratio/etc itself

###Install 
---
1. Follow the 'Installation" <a href="https://docs.docker.com/installation/mac/">steps</a> and download the b2d package  
2. Launch boot2docker from your applications  
3. Follow the <a href="http://yelp.github.io/MOE/install.html">install</a> steps from the _git clone ..._ code block     
4. The final command _docker run -p ..._ will hang in the command prompt. When it does, wait a few minutes and then terminate the process with _Ctrl + c_. You should get an output that says "Congratulations! MOE is now running" etc.
5. Run the _docker run -p ..._ command again and let the window hang. Meanwhile, open a new b2d terminal from your Applications. Perform the command _docker ip_ and copy the address. With both b2d windows running, open your browser and go to http://docker_ip_address:6543


Notes taken from http://yelp.github.io/MOE/objective_functions.html