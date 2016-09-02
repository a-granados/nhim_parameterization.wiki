This is a general purpose collection of tools aiming to compute Normally Hyperbolic Manfiold (NHIMs) by beams of the so-called Parameterization method developed by Cabré, de la Llave and Fontich (see <a href="http://www.sciencedirect.com/science/article/pii/S0022039604005170"> this paper </a>).
It is here implemented following the Newton-like method described in Chapter 5 of the <a href="http://www.springer.com/gp/book/9783319296609"> book </a> by Haro, Canadell, Figueras, Luque and Mondelo.
Taking advantage of grid formulation, the software is parallelized with OpenMP and makes use of all available processors.
All functions are interpolated using GSL 2-dimensional libraries and the user can use between linear and cubic splines.

Initially, these tools were programmed to compute a NHIM in an energy harvesting system based on two coupled piezoelectric oscillators under a periodic forcing. There results can be found in the <a href="agranados.no-ip.org/publications/harvesting_nhim.pdf"> paper</a>. Therefore, although the software is general, the current version has the following limitations:
- It is implemented for maps
- It is limited to two-dimensional NHIMs for maps
- the dimension of the stable and unstable leafs is limited to two and one, respectively.