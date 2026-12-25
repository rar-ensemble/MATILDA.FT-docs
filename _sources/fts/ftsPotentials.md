# FTS Potentials


## Edwards potential

$$
\beta U = \frac{1}{2 u_0} \int d\mathbf{r} \; [\hat\rho(\mathbf{r})]^2
$$

## Helfand potential

$$
\beta U = \frac{1}{2\kappa} \int d\mathbf{r} \; [\hat \rho( \mathbf{r}) - \rho_0]^2
$$


## Incompressibility

This is the Helfand potential in the limit $\kappa \rightarrow \infty$, though using the limiting behavior tends to be more effective than just using a large value of $\kappa$. The partition function is modified to include an explicit constraint, 

$$
\delta [ \hat \rho_{+}(\mathbf{r}) - \rho_0] = \int \mathcal{D}w_+ \; e^{-i \int d\mathbf{r} \, w_+(\mathbf{r}) \, [ \hat \rho_{+}(\mathbf{r}) - \rho_0] }
$$

## Flory potential

Dimensionless form, the product $\chi_{IJ}N_r$ is specified in input file. Generates two fields, $w_{IJ}^{(+)}$ and $w_{IJ}^{(-)}$.

$$
\beta U_{FH} = \frac{\chi_{IJ} N_r}{C} \int d\mathbf{r} \; \hat \rho_I(\mathbf{r}) \, \hat \rho_J(\mathbf{r})
$$

## Wall potential

`
potential wall [string species] [string wall species] [float prefactor] [optional arguments]
`

Adds an additional Flory-like repulsion between a wall and one of the species in the box of the form  
$$
\beta U = \frac{\chi_{IW} \; N_r}{C} \int d\mb r \; \hat \rho_I(\mb r) \, \hat \rho_{W}(\mb r)  
$$

Optional arguments:  
- `xrange [float xmin] [float xmax]` range in $x$ where potential is applied  
- `yrange [float ymin] [float ymax]` similar  
- `zrange [float zmin] [float zmax]` similar  

Setting the range options is effectively multiplying the above potential with Heaviside functions that limit the range of application of the potential. In other words, it is set to zero outside those ranges.



## Tensor Wall potential

`
potential tensor_wall [string species] [string wall species] [float prefactor] [optional arguments]
`

Adds an additional Flory-like repulsion between a wall and one of the species in the box of the form  
$$
\beta U = \frac{A_o \; N_r}{C} \int d\mb r \; \hat{\mb S}(\mb r) : \mb M_w \; \hat\rho_W(\mb r).  
$$
$\mb{M}_w = \mb u \mb u - \frac{\mb I}{d}$ with $d$ the dimensionality of the simulation and $\mb u$ the orientation imposed by the field. The species specified as the wall must have a wall molecule previously defined.

Optional arguments:  
- `xrange [float xmin] [float xmax]` range in $x$ where potential is applied. Default $x_{min} = 0, x_{max} = L_x$.  
- `yrange [float ymin] [float ymax]` similar  
- `zrange [float zmin] [float zmax]` similar  
- `u [float ux...]` orientation vector used to contruct orientation field. $u$ is normalized internally, so a vector of any magnitude can be used. Default: $\mb u = \mb e_x$.

Setting the range options is effectively multiplying the above potential with Heaviside functions that limit the range of application of the potential. In other words, it is set to zero outside those ranges.



## Particle potential

Nomenclature likely to change, but prefactor is specified as bare $\chi$ (not $\chi N_r$).

$$
\beta U = \frac{\chi_{IP}}{C} \int d\mb r \; \hat \rho_I(\mb r) \, \hat \rho_{P}(\mb r)
$$