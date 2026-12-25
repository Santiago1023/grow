
skeleton abstraction


ebpf program contain two parts:

userspace entrypoint -> c file
execute the application
this is the control plane, load the ebpf program into the kernel

kernel space


struct map:
contains a hash map,
max entries, when the map is allocated the kernel allocates the max number
key, unsigned 16 bits
value, l3proto_stats (we define this)


SEC("tc")   hint to libpf
__sk_buff -> go to the linux kernel itself.
we only need two, data and data_end

ethhdr

bpf_map_lookup_elem -> is a helper

we must check if the val is null, because when you load the code, the hash map is empty

# exercises

modify the program
modify the key of the map
map entry identy a flow


# 12 noviembre
para hacer el 4 hay que entender los campos de cada protocolo.
Para las cabeceras ethernet, ip, tcp/udp se debe saber 3 cosas:
- cuanto mide
- donde están los campos que necesito
- qué campo te dice qué protocolo viene después

recibimos un buffer de bytes sin estructura.
ctx->data empieza en la cabecera ethernet, apunta justo a la MAC destino, el preambulo no se tiene en cuenta porque el NIC no lo muestra.
struct ethdr *eth = data;
el campo EtherType de ethernet te dice qué protocolo sigue, en struct ethdr se llama h_proto, el mismo que ya usa el programa como key del map.
con 14 bytes comenzaría la cabecera del siguiente protocolo. Bytes del 0-13 son la cabecera ethernet (6+6+2) y la siguiente cabecera empieza en el offset 14.

eth es un puntero a struct ethdr , size(*eth) es el tamaño de esa struct: 14bytes.

Para cada cabecera, debo entender el patrón:
- donde empieza la cabecera
- la interpreto como la struct correspondiente
- compruebo que cabe entera antes de data_end
- solo entonces leo sus campos


bueno decir que para ver todo con más detalle, corrí wsl ubuntu en mi vscode, y busqué la struct de ethr, ip, y los demas

el valor de ihdr está en 4 bits, en 4 bits se pueden hacer 16 numeros, entonces es posible que estén del 0 al 15 como tal. Hay que verificar que sea > 5 que es el numero de filas de 32 bits que tiene la cabecera, y este es el valor minimo, como maximo tiene 15 filas. 

ihl*4 te da el tamaño de la cabecera ip.
Dede el inicio de IP basta con saltar ihl*4 bytes para llegar a TCP/UDP

Ahora ordena los pasos. Ya tienes las piezas:

a) Comprobar que ihl >= 5
b) Comprobar que los 20 bytes fijos de IP caben antes de data_end
c) Calcular dónde empieza la capa 4 con ihl * 4
d) Leer ip->ihl
e) Comprobar que la cabecera TCP/UDP cabe antes de data_end









algo que he aprendido en la unviersidad es, lo que evitas el dia de hoy, puede ser que te haga falta el dia de mañana, lo que te saltes te va hacer falta, por eso aunque no nos gusten los temas, lo mejor que se puede hacer es tener actitud y disposicion para las cosas, llegar temprano, no ver el celular, prestar atencion, hacer preguntas, evitar el mecanismo de defensa de "ah, no, esa materia es muy maluca" por dura que sea, antes veala como un reto profesional y academico, para medirse el aceite, qué tan bueno soy, qué tantas cosas puedo aprender, etc


la importancia de los eventos, que iba a saber yo que en un evento de la cncf donde me hablaron de eBPF, ni idea de qué era, ni qué hacía, iba a ser parte de un proyecto personal en el politecnico de turin, 2 o 3 años despues de que vi esa charla. 
A veces no sé que pensar, si son coincidencias, o simplemente es la vida enseñandote algo en algun momento especifico de la vida, que más adelante necesitarás, todo a su debido tiempo.
