# De uma forma mais clara:

CREATE TABLE supervisores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  localizacao VARCHAR(255) NOT NULL,
  situacao VARCHAR(255) NOT NULL,
  equipe_id INT NOT NULL,
  FOREIGN KEY(equipe_id) REFERENCES equipes(id) ON DELETE CASCADE
);

CREATE TABLE equipamentos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  status VARCHAR(255) NOT NULL,
  supervisor_id INT NOT NULL,
  FOREIGN KEY(supervisor_id) REFERENCES supervisores(id) ON DELETE CASCADE
);

CREATE TABLE operadores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  inquilino VARCHAR(255) NOT NULL,
  operacao_status VARCHAR(255) NOT NULL,
  equipe_id INT NOT NULL,
  FOREIGN KEY(equipe_id) REFERENCES equipes(id) ON DELETE CASCADE
);

CREATE TABLE obstrucoes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  operador_id INT NOT NULL,
  horario DATETIME NOT NULL,
  localizacao VARCHAR(255) NOT NULL,
  FOREIGN KEY(operador_id) REFERENCES operadores(id) ON DELETE CASCADE
);

CREATE TABLE equipes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  distancia_perimetro INT NOT NULL,
  areas_zonas_perimetros VARCHAR(255) NOT NULL,
  areas_obstrucoes VARCHAR(255) NOT NULL
);