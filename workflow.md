1. start
   ```go
   var errs errors.Err
   ```
1. error occurs in come code somewhere
   ```go
   err := someFunc()
   ```
1. capture and wrap the error to add context
   ```go
   if nil != err {
	   errs = errors.Wrap(err, 0, "the call to someFunc to do some particular work failed")
   }
   ```
