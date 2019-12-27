Enlace al Drive del grupo C1 de Ingeniería del Software Testing:

https://drive.google.com/open?id=1c2FT4FdcA2pW1duBG5a0aW4XwjU8HJyp

Enlace al Drive del grupo C1 de Ingeniería del Software Plan De Mantenimiento:

https://drive.google.com/open?id=1CU-zqTCmmOPnoKsqsYuvyGOBKekHTYFG

Enlace al Drive del grupo C1 de Ingeniería del Software a los Informes antes del Mantenimiento:

https://drive.google.com/open?id=15FZZB53ql1QSuAPLV3ylmyQuybqFELue

https://drive.google.com/open?id=1FiCkIdIEwUb0xH8u4aVEZoI66wV8qgl8

https://drive.google.com/open?id=1pA87IcA5-mYMkR43lyA7Bf4q1UUWYKpY

Enlace al Drive del grupo C1 de Ingeneriía del Software Informe Mantenimiento

https://drive.google.com/open?id=1b1ljUo6qFigBtcZGkXvJ9ZfxhcV4lVkJ

Enlace al Drive del grupo C1 de Ingeniería del Software a los Informes despues del Mantenimiento:

https://drive.google.com/open?id=10HqyqGNPtZDWnZuGsZgU97rdYAKWTLyA

https://drive.google.com/open?id=1v0K8o2yZ78o3JM0vlRs4otPl9tkr80-b

https://drive.google.com/open?id=1nYxZd9UiUimJa36WJCXXdZ37soPyN00O

Debido a que al eliminar el método:
	@Autowired
	private void loadDAO(CuentaDAO cuentaDao, MovimientoCuentaDAO movimientoDao, 
			ClienteDAO clienteDAO, MovimientoTarjetaCreditoDAO movimientoTCDAO, TarjetaDebitoDAO          tarjetaDebitoDAO,TarjetaCreditoDAO tarjetaCreditoDAO) {
		Manager.cuentaDAO = cuentaDao;
		Manager.movimientoDAO = movimientoDao;
		Manager.clienteDAO = clienteDAO;
		Manager.movimientoTarjetaCreditoDAO = movimientoTCDAO;
		Manager.tarjetaDebitoDAO = tarjetaDebitoDAO;
		Manager.tarjetaCreditoDAO = tarjetaCreditoDAO;
         }
	