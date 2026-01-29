# nota---atletas
Appi de notas de atletas 
function calcularMediaAtletas(objAtletas) {

  for (let i = 0; i < objAtletas.length; i++) {

    let atleta = objAtletas[i];
    let notas = atleta.notas.slice(); // copia do array para não alterar o original

    // Ordena as notas em ordem crescente
    notas.sort((a, b) => a - b);

    // Remove a menor e a maior nota
    let notasComputadas = notas.slice(1, 4);

    // Calcula a soma das notas válidas
    let soma = 0;
    notasComputadas.forEach(nota => {
      soma += nota;
    });

    // Calcula a média
    let media = soma / notasComputadas.length;

    // Exibe os dados
    console.log(`Atleta: ${atleta.nome}`);
    console.log(`Notas Obtidas: ${notas.join(",")}`);
    console.log(`Média Válida: ${media}`);
    console.log("");
  }
}
