`--
-- Estrutura da tabela `tbPermissoes`
--

CREATE TABLE IF NOT EXISTS `tbPermissoes` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `nome` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=4 ;

--
-- Extraindo dados da tabela `tbPermissoes`
--

INSERT INTO `tbPermissoes` (`id`, `nome`) VALUES
(1, 'Usuário'),
(2, 'Tarifador'),
(3, 'Administrador');`