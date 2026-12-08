resumen_figuras.Rmd
================
Claudia Frías Cabello
2026-12-08

Bloque 2: Visualización gráfica.

``` r
library(ggplot2)


airquality |> 
  ggplot(aes(x = Temp))+
  geom_histogram()+
  labs(title = "Distribución de la temperatura")
```

    ## `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](resumen_figuras_files/figure-gfm/raficos-1.png)<!-- -->
