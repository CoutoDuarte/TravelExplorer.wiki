CREATE TABLE FUNCIONARIO (idFuncionario int PRIMARY KEY,
						 nome varchar(50),
						email varchar(50),
						telefone int,
						salario float);

CREATE TABLE FUNCAO (idFuncao int PRIMARY KEY,
					nome varchar(50),
					descricao varchar(50));

CREATE TABLE FUNCIONARIO_FUNCAO(idFuncionario int REFERENCES FUNCIONARIO(idFuncionario),
								idFuncao int REFERENCES FUNCAO(idFuncao),
								PRIMARY KEY (idFuncionario, idFuncao));

CREATE TABLE PERMISSAO (idPermissao int PRIMARY KEY,
						nome varchar(50),
						descricao varchar(50));
						 
CREATE TABLE FUNCAO_PERMISSAO(idFuncao int REFERENCES FUNCAO(idFuncao),
							idPermissao int REFERENCES PERMISSAO(idPermissao),
							PRIMARY KEY (idFuncao, idPermissao));

CREATE TABLE CLIENTE(idCliente int PRIMARY KEY,
					nome varchar(50),
					email varchar(50),
					morada varchar(50),
					NIF int,
					telemovel int,
					data_nascimento date);

CREATE TABLE FUNCIONARIO_CLIENTE(idFuncionario int REFERENCES FUNCIONARIO(idFuncionario),
								idCliente int REFERENCES CLIENTE(idCliente),
								PRIMARY KEY (idFuncionario, idCliente));
								

CREATE TABLE RESERVA(idReserva int PRIMARY KEY,
					data_reserva date,
					total_pagar float,
					estado varchar(50),
					idCliente int REFERENCES CLIENTE(idCliente));

CREATE TABLE PAGAMENTO(idPagamento int PRIMARY KEY,
						valor float,
						metodo varchar(50),
						data_pagamento date,
						idCliente int REFERENCES CLIENTE(idCliente),
						idReserva int REFERENCES RESERVA(idReserva));

CREATE TABLE PACOTE(idPacote int PRIMARY KEY,
					descricao varchar(50),
					nome varchar(50),
					preco_base float,
					numero_pessoas_adultas int,
					numero_criancas int,
					idReserva int REFERENCES RESERVA(idReserva));

CREATE TABLE VIAGENS(idViagem int PRIMARY KEY,
					numero_bilhetes_adulto int,
					numero_bilhetes_crianca int,
					preco float,
					origem varchar(50),
					destino varchar(50),
					data_hora_partida DATETIME,
					data_hora_regresso DATETIME,
					descricao varchar(50),
					empresa varchar(50));

CREATE TABLE PACOTE_VIAGENS(idPacote int REFERENCES PACOTE(idPacote),
							idViagem int REFERENCES VIAGENS(idViagem),
							PRIMARY KEY (idPacote, idViagem));
							

CREATE TABLE ALOJAMENTO(idAlojamento int PRIMARY KEY,
						nome varchar(50),
						morada varchar(50),
						num_pessoas int,
						tipo_quarto varchar(50),
						tipo_estadia varchar(50),
						preco float);
						
CREATE TABLE PACOTE_ALOJAMENTO(idPacote int REFERENCES PACOTE(idPacote),
								idAlojamento int REFERENCES ALOJAMENTO(idAlojamento),
								PRIMARY KEY(idPacote, idAlojamento));

CREATE TABLE TRANSPORTE(idTransporte int PRIMARY KEY,
						empresa varchar(50),
						tipo varchar(50),
						origem varchar(50),
						destino varchar(50),
						data_hora_partida DATETIME,
						data_hora_chegada DATETIME,
						preco float,
						lugares int);

CREATE TABLE PACOTE_TRANSPORTE(idPacote int REFERENCES PACOTE(idPacote),
								idTransporte int REFERENCES TRANSPORTE(idTransporte),
								PRIMARY KEY (idPacote, idTransporte));

ALTER TABLE RESERVA
ADD idPacote int REFERENCES PACOTE(idPacote);

ALTER TABLE CLIENTE
ADD COLUMN password_hash VARCHAR(100) NOT NULL,
ADD UNIQUE KEY uq_cliente_email (email);

ALTER TABLE FUNCIONARIO
ADD COLUMN password_hash VARCHAR(100) NOT NULL,
ADD UNIQUE KEY uq_funcionario_email (email);

CREATE TABLE CLIENTE_OFERTA_GUARDADA(idCliente int REFERENCES CLIENTE(idCliente),
									idPacote int REFERENCES PACOTE(idPacote),
									data_guardado DATETIME DEFAULT CURRENT_TIMESTAMP,
									PRIMARY KEY(idCliente, idPacote));