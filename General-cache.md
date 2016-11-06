* @ApplicationException
** By default within EJB is always thrown EJB runtime exception, wrapping the final exceptions. E.g. CategoryResource.java if the FieldNotValidException is throw, than in integration test we get EJB exception wrapping this exception. Adding this annotation will cause that we get just FieldNotValidException, instead of EJB exception
