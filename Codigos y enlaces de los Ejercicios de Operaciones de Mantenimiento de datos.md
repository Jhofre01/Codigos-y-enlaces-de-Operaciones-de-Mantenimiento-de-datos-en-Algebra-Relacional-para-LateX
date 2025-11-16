   # Operacion de Mantenimiento de datos: BORRADO
  # Ejercicio 1
 # Enlace y codigos de la ecuacion del ejercicio1 de BORRADO
https://latex.codecogs.com/png.latex?\dpi{200}\Large\;r=\sigma_{\text{nombrecliente}=\text{'ANTONIO CASTRO GALLARDO'}}\bigl(\text{cliente}\;\bowtie\;\text{ctacliente}\;\bowtie\;\text{cuenta}\bigr)
$$ \text{cuenta1} = \text{cuenta} - \pi_{\text{numcta},\,\text{numsucursal},\,\text{saldo},\,\text{fecha}}(r) $$
$$ \text{ctacliente1} = \text{ctacliente} - \pi_{\text{numcta},\,\text{idcliente}}(r) $$
$$ \sigma_{\text{numcta}='C\!-\!01034'}(\text{ctacliente1}) $$
$$ \sigma_{\text{numcta}='C\!-\!01034'}(\text{ctacliente}) $$
$$ \sigma_{\text{numcta}='C\!-\!01034'}(\text{cuenta1}) $$
$$ \sigma_{\text{numcta}='C\!-\!01034'}(\text{cuenta}) $$

  # Ejercicio 2
 # Codigos y enlace de la ecuacion del ejercicio2 de BORRADO
$$ b = \sigma_{\text{importe} \ge 5000 \;\wedge\; \text{importe} \le 20000}(\text{prestamo}) $$
$$ \text{prestamo1} = \text{prestamo} - b $$
https://latex.codecogs.com/png.latex?\dpi{200}\Large\;\text{prestatario1}=\text{prestatario}\;\bowtie\;\pi_{\text{numprestamo}}(\text{prestamo1})
$$ \text{prestatario1} $$

  # Ejercicio 3
 # Enlaces y codigos de la ecuacion del ejercicio3 de BORRADO
https://latex.codecogs.com/png.latex?\dpi{200}\Large\;m=\sigma_{\text{estado}=\text{'CAMPECHE'}}\bigl(\text{cuenta}\;\bowtie\;\text{sucursal}\bigr)
$$ \text{cuenta1} = \text{cuenta}
- \pi_{\text{numcta},\,\text{numsucursal},\,\text{saldo},\,\text{fecha}}(m) $$
https://latex.codecogs.com/png.latex?\dpi{200}\Large\;\text{ctacliente1}=\text{ctacliente}\;\bowtie\;\text{cuenta1}
$$ \text{ctacliente1} $$

   # Operacion de Mantenimiento de datos: Inserción
  # Ejercicio 1
 # Codigos de la ecuacion del ejercicio1 de Inserción
$$ \sigma_{\text{nombresucursal}=\text{'ACAPULCO'}}(\text{sucursal}) $$
$$ \text{cuenta1}=\text{cuenta}\;\cup\;
\bigl\{(\text{numcta}:\text{string},\;
\text{numsucursal}:\text{number},\;
\text{saldo}:\text{number},\;
\text{fecha}:\text{date})\;=\;
('C\text{-}09111',121,30000,\text{2020-03-22})\bigr\} $$
$$ \sigma_{\text{nombrecliente}=\text{'ANTONIO CASTRO GALLADOR'}}(\text{cliente}) $$
$$ \text{ctacliente1}=\text{ctacliente}\;\cup\;
\bigl\{(\text{numcta}:\text{string},\;
\text{idcliente}:\text{number})\;=\;('C\text{-}09111',1035)\bigr\} $$
$$ \sigma_{\text{idcliente}=1035}(\text{ctacliente1}) $$

  # Ejercicio 2
 # Enlace y codigos de la ecuacion del ejercicio2 de Inserción
https://latex.codecogs.com/png.latex?\dpi{200}\Large%20r%20=%20\sigma_{\text{nombresucursal}='TONALA'}(\text{prestatario}\bowtie\text{prestamo}\bowtie\text{sucursal})
$$ \text{cuenta1} = \text{cuenta} \cup 
\bigl( \pi_{\text{numprestamo},\text{numsucursal}}(r) \bigr)
\times
\{ (\text{saldo} : 15000,\ \text{fecha} : \text{2020-03-22}) \} $$
$$ \text{cuenta1} $$

   # Operacion de Mantenimiento de datos: Actualización
  # Ejercicio 1
 # Codigos de la ecuacion del ejercicio1 de Actualización
$$ r = \sigma_{\text{numcta} = 'C-01610'}(\text{cuenta}) $$
$$ \text{cuenta1} = \text{cuenta} - r $$
$$ \text{cuenta2} =
\text{cuenta1} \cup
\pi_{\text{numcta},\text{numsucursal},\ \text{saldonuevo}\leftarrow(\text{saldo} \times 0.9),\ \text{fecha}}
(r) $$
$$ \sigma_{\text{numcta} = 'C-01610'}(\text{cuenta2}) $$

  # Ejercicio 2
 # Codigos de la ecuacion del ejercicio2 de Actualización
$$ \text{cuenta1} =
\pi_{\text{numcta},\ \text{numsucursal},\ \text{saldonuevo}\leftarrow(\text{saldo}\times1.05),\ \text{fecha}}
(\text{cuenta}) $$
$$ \pi_{\text{numcta},\ \text{numsucursal},\ \text{saldo}\leftarrow\text{saldonuevo},\ \text{fecha}}
(\text{cuenta1}) $$

  # Ejercicio 3
 # Codigos de la ecuacion del ejercicio2 de Actualización
$$ r =
\pi_{\text{numcta},\ \text{numsucursal},\ \text{saldonuevo}\leftarrow(\text{saldo}\times0.94),\ \text{fecha}}
\bigl( \sigma_{\text{saldo} > 100000}(\text{cuenta}) \bigr) $$
$$ s =
\pi_{\text{numcta},\ \text{numsucursal},\ \text{saldonuevo}\leftarrow(\text{saldo}\times0.95),\ \text{fecha}}
\bigl( \sigma_{\text{saldo} \le 100000}(\text{cuenta}) \bigr) $$
$$ \text{cuenta1} = r \cup s $$
$$ \pi_{\text{numcta},\ \text{numsucursal},\ \text{saldo}\leftarrow\text{saldonuevo},\ \text{fecha}}
(\text{cuenta1}) $$
