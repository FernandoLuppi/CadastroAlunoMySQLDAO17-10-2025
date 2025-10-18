# CadastroAlunoMySQLDAO17-10-2025

CREATE DATABASE IF NOT EXISTS db_alunos;
USE db_alunos;
DROP TABLE IF EXISTS tb_alunos;
CREATE TABLE tb_alunos (
id INTEGER NOT NULL,
nome VARCHAR(100),
idade INTEGER,
curso VARCHAR(50),
fase INTEGER,
PRIMARY KEY(id)
);

INSERT INTO tb_alunos(id,nome,idade,curso,fase) VALUES
(1,"Teste",35,"Sistemas",7);

SELECT * FROM tb_alunos;

UPDATE tb_alunos SET nome = "João", idade = 36 , curso = "CCP", fase
= 1 WHERE id = 1;

DELETE FROM tb_alunos WHERE id = 1;
