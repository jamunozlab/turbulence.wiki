# Rad commands
/shared/Ansys/ansys_inc/v193/fluent/bin/fluent 3d -t8 -platform=intel -slurm -g -I test.jou

## Github on Rad
If you don't already have an ssh key

    $ ssh-keygen -t rsa -b 4096 -C "your_email@example.edu"


# Code snippets

## ML
    w, b, X, Y = np.array([[1.],[2.]]), 2., np.array([[1.0, 2.0, -1.0],[3.0, 4.0, -3.2]]), np.array([[1, 0, 1]])
 
    def sigmoid(Z): 
        s = 1/(1+np.exp(-Z))
        return s
 
    A = sigmoid(np.dot(w.T, X) + b)
 
    cost = Y * np.log(A) + ((1-Y) * np.log(1-A))
 
    -cost.sum() / 3

Last one evaluates to 5.801545319394553
