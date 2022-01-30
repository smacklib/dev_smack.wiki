# CachedHolder

Goal is to centralise code sections like:
```
private String _value;

String getValue() {
  if ( _value == null )
    _value = constructValue();
  return _value;
```
to
```
private CachedHolder<String> _value = new CachedHolder<>( this::constructValue );

String getValue() {
  return _value.get();
}
```