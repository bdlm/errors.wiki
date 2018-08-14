1. start
   ```go
   var errs errors.Err
   var err error
   ```
1. error occurs in come code somewhere
   ```go
   err = someFunc()
   ```
1. capture and wrap the error to add context
   ```go
   if nil != err {
       errs = errors.Wrap(err, 0, "the call to someFunc to do some particular work failed")
   }
   ```
1. do some more work, repeat
   ```go
   // if someFunc failed do a thing
   if nil != err {
       errs = errors.Wrap(err, 0, "the call to someFunc while trying to do allTheWork failed")
       err = buidSome()
       if nil != err {
           errs = errors.Wrap(err, 0, "could not build 'some'")
       }
   }
   ```
1. return standard error
   ```go
   func allTheStuff() error {
       var errs errors.Err
       var err error

       err = someFunc()
       // if someFunc failed do a thing
       if nil != err {
           errs = errors.Wrap(err, 0, "the call to someFunc while trying to do allTheWork failed")
           err = buidSome()
           if nil != err {
               errs = errors.Wrap(err, FailedToBuild, "could not build 'some'")
           }
       }
       return errs
   }
   ```

1. capture and handle
   ```go
   func main() {
       errs := allTheStuff()
       for _, err := range errs.(errors.Err) {
           switch err.Err().(type) {
           case BuildErr:
                  log.Fatalf("%+v", errs)
           }
       }
       log.Errorf("%+v", errs)
   }
   ```










