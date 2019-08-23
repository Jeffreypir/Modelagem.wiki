# Despacho de Energia Hidrotérmico 

Autor: Jefferson Bezerra dos Santos

O estudo de despacho de energia está sendo constituído em etapas elencadas a seguir.

## Etapa 1: Estudo de caso

Estudo dos principais modelos para análise do despacho de energia, em particular o caso brasileiro.  
Ao longo do trabalho verificou-se que a utilização da Programação Dinâmica Dual Estocástica possui  
qualidades excepcionais para descrever o despacho de energia. Desta forma, sendo escolhida como a  
base para o estudo.

## Etapa 2 : Criação do modelo para análise.

O Modelo é constituído por duas usinas em cascata hidrelétrica H1 e hidrelétrica H2   
e duas termelétricas associdas T1 e T2. O sistema deve suprir a demanda dada por,

&rho;<sub>1</sub>vtH<sub>1</sub> + &rho;<sub>2</sub>vtH<sub>2</sub> + G1 + G2 = Demanda,

* _&rho;<sub>1</sub>_ produtibilidade da Hidrelétrica H1;
* _vH<sub>1</sub>_ volume vértido da Hidrelétrica H1; 
* _&rho;<sub>2</sub>_ produtibilidade da Hidrelétrica H2;
* _vH<sub>2</sub>_ volume vértido da Hidrelétrica H2.

E respeitando-se o balanço hídrico,

_vt = VIN + VIC - VT - VV_. 

* _vt_ volume em qualquer instante de tempo;
* _VIN_ volume inicial da Hidrelétrica;
* _VIC_ volume incremental da Hidrelétria;
* _VT_ volume turbinado;
* _VV_ volume vertido;

