# Reporte Técnico: Protocolo de Consenso SCP (Stellar Consensus Protocol)

## 1. Fundamentos del SCP
El **Stellar Consensus Protocol (SCP)** se basa en el concepto de **Federated Byzantine Agreement (FBA)**, lo que permite a la red alcanzar consenso de manera **descentralizada**, **rápida**, **segura** y flexible.

Los cuatro pilares principales son:

1. **Control Descentralizado**  
   SCP no depende de un nodo central o de una autoridad única. Cada participante elige sus nodos de confianza, lo que permite que el sistema sea resistente a fallos y ataques centralizados.

2. **Baja Latencia**  
   Las transacciones se confirman en **segundos**, mucho más rápido que en PoW como Bitcoin. Esto permite aplicaciones financieras que requieren rapidez en la liquidación de operaciones.

3. **Confianza Flexible (Flexible Trust)**  
   Cada nodo define su propio conjunto de nodos de confianza (**Quorum Slices**), lo que significa que la confianza es **personalizada y federada**, en lugar de imponer una jerarquía rígida.

4. **Seguridad Asintótica**  
   A medida que más nodos honestos participan y el sistema crece, la probabilidad de que una transacción inválida se confirme se acerca a **cero**. SCP garantiza que los acuerdos son **irreversibles** una vez alcanzado el consenso, incluso en entornos con nodos maliciosos.

---

## 2. Análisis de Quorum Slices
Un **Quorum Slice** es un subconjunto de nodos en el que un nodo confía para tomar decisiones de consenso. Cuando se combinan todos los quorum slices de la red, se forma un **quórum global** capaz de validar transacciones de manera colectiva.  

- **Evita la centralización:** cada nodo puede escoger sus fuentes de confianza, evitando que un solo grupo domine el consenso.  
- **Proceso de votación:**  
  1. Un nodo propone una transacción.  
  2. Su Quorum Slice valida la propuesta.  
  3. Los votos se propagan y, cuando el quórum global alcanza un umbral de acuerdo, la transacción se confirma.  

Esto garantiza que el consenso se logre de manera **federada**, no dependiente de todos los nodos ni de un solo líder.

---

## 3. Comparativa Técnica: SCP vs PoW / PoS

| Mecanismo de Consenso | Tiempo de Confirmación | Consumo Energético | Finalidad (Finality) | Observaciones |
|-----------------------|---------------------|-----------------|--------------------|---------------|
| SCP (Stellar)         | 3-5 segundos        | Muy bajo        | Instantánea        | Ideal para pagos y transferencias rápidas |
| PoW (Bitcoin)         | 10-60 minutos       | Muy alto        | Probabilística     | Segura, pero lenta y costosa energéticamente |
| PoS (Ethereum 2.0)    | 10-30 segundos      | Moderado        | Casi instantánea   | Menor consumo que PoW, seguridad depende del stake |

**Análisis:**  
- SCP es significativamente más rápido que PoW y PoS.  
- Consume muy poca energía comparado con PoW, lo que lo hace sostenible.  
- Garantiza finality inmediata, a diferencia de PoW donde la reversión es posible hasta varios bloques.

---

## 4. Limitaciones y Factibilidad
**Limitaciones:**
1. **Dependencia de nodos de confianza:** si un nodo elige nodos maliciosos en su quorum slice, podría retrasar transacciones.  
2. **Escalabilidad:** aunque SCP es eficiente, requiere coordinación en quorum slices, lo que podría complicar redes extremadamente grandes.  
3. **Confianza federada:** la selección de nodos de confianza es subjetiva y requiere cuidado para evitar sesgos o concentración de poder.



**Casos de uso recomendados:**
- Pagos internacionales en tiempo real (ej. remesas).  
- Transferencias de activos tokenizados.  
- Redes financieras privadas donde se requiere rapidez y baja energía, sin depender de minería.

---
**5. Simulador**

<img width="1912" height="854" alt="image" src="https://github.com/user-attachments/assets/73ddb197-7de7-4af1-b4bd-8d22c36086eb" />

--- 

<img width="1919" height="845" alt="image" src="https://github.com/user-attachments/assets/c6919827-1f6e-46a2-86c8-f45ce1f9a1cc" />

---
<img width="1913" height="780" alt="image" src="https://github.com/user-attachments/assets/44397fc3-bd87-4fde-a908-c3f62f26d89e" />


---

** 6. Referencias APA**
- Mazieres, D. (2015). *The Stellar Consensus Protocol: A Federated Model for Internet-level Consensus*. Stellar Development Foundation.  
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System*.  
- Buterin, V. (2020). *Ethereum 2.0 Specifications*. Ethereum Foundation.  
- Stellar Development Foundation. (2023). *How Stellar Works*. Recuperado de https://www.stellar.org