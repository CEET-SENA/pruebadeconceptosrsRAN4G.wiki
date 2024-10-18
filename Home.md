<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="http://www.openairinterface.org/">
         <img src="https://github.com/CEET-SENA/spectrumanalyzer/assets/172843591/c4225b60-514d-483d-aec1-66559bcf4329" alt="" border=3 height=50 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "5">Prueba de concepto srsRAN 4G</font></b>
    </td>
  </tr>
</table>

# Author
**Luis Felipe Ariza Vesga** (larizav@sena.edu.co)
# Descripción
Mostraremos como se realiza desde ceros la implementacion de una red celular privada 4G utilizando el software srsRAN y la USRP b200-mini-i en Ubuntu 24.04
# Descarga de las siguientes librerias necesarias
```shell
sudo apt-get install build-essential cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev
```
# Descarga del repositorio desde Github y compilacion del repositorio
Ejecutamos el siguiente codigo para descargar el repositorio desde la fuente

```shell
git clone https://github.com/srsRAN/srsRAN_4G.git
cd srsRAN_4G
mkdir build
cd build
cmake ../
make
make test
```
# Instalacion de srsRAN
```shell
sudo make install
srsran_install_configs.sh user
```
# Creacion de base de datos de la informacion de los usuarios en el HSS del srsEPC

```shell
#                                                                                           
# .csv to store UE's information in HSS                                                     
# Kept in the following format: "Name,Auth,IMSI,Key,OP_Type,OP/OPc,AMF,SQN,QCI,IP_alloc"  
#                                                                                           
# Name:     Human readable name to help distinguish UE's. Ignored by the HSS                
# Auth:     Authentication algorithm used by the UE. Valid algorithms are XOR               
#           (xor) and MILENAGE (mil)                                                        
# IMSI:     UE's IMSI value                                                                 
# Key:      UE's key, where other keys are derived from. Stored in hexadecimal              
# OP_Type:  Operator's code type, either OP or OPc                                          
# OP/OPc:   Operator Code/Cyphered Operator Code, stored in hexadecimal                     
# AMF:      Authentication management field, stored in hexadecimal                          
# SQN:      UE's Sequence number for freshness of the authentication                        
# QCI:      QoS Class Identifier for the UE's default bearer.                               
# IP_alloc: IP allocation stratagy for the SPGW.                                            
#           With 'dynamic' the SPGW will automatically allocate IPs                         
#           With a valid IPv4 (e.g. '172.16.0.2') the UE will have a statically assigned IP.
#                                                                                           
# Note: Lines starting by '#' are ignored and will be overwritten                           
SENA1,mil,001010000010001,5BAD8598D1F631E3ED76F9333B8AA26F,opc,BA5205DDC6FCA1DF6B83A1CC69859514,8000,0000000001c5,7,dynamic
SENA2,mil,001010000010002,DA4EDB6503743D404DA2F91A4446C26F,opc,1CFA68FDE88DCA322C1BF33D0F2709A0,8000,00000000ff89,7,dynamic
SENA3,mil,001010000010003,77D10F5D09292E898DA97F36CBA22275,opc,15F2BE54160B450B79BD425EC10B4C81,8000,000000009ffe,7,dynamic
SENA4,mil,001010000010004,F47B5443F09760E05BDEF9D10A86D6C3,opc,235328F1832BC91BBD7A0CBD271E4DC9,8000,000000000228,7,dynamic
SENA5,mil,001010000010005,7E4398F2720DB23C49D711C19E2C4738,opc,BF8A9A0FE50B68215B8462791F2B6254,8000,00000000b8e8,7,dynamic
SENA6,mil,001010000010006,674E74E187D604A923E2614184CF6912,opc,A97AEDAE1876B03B321278978AAC3AD8,8000,00000000030e,7,dynamic
SENA7,mil,001010000010007,FABB585E5D82F89AB66728D945603E71,opc,92639359563FF33FFFDE8D75EAD9596A,8000,0000000001c5,7,dynamic
SENA8,mil,001010000010008,D16E183E912C7F2CF4832207B3F58D3F,opc,75AE45E2B4BB8664B523177C444A14A0,8000,0000000001c5,7,dynamic
SENA9,mil,001010000010009,37E439EA2BD7F361F850C5F58CA20DD7,opc,A75DC1873E450721295B9B04D2A7AE6A,8000,0000000001c5,7,dynamic
SENA10,mil,001010000010010,60708BDDF6326C6BFA8037B1102142C1,opc,4BA3082D54CC63289EF2CCE378370629,8000,0000000001c5,7,dynamic
```
# Creacion del archivo de configuracion del epc

```shell

```
# Creacion del archivo de configuracion del eNB

```shell

```