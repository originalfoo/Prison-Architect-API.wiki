stub

Note that the `.Needs.Alcohol` and `.Needs.Drugs` needs will be `nil` if the prisoner does not have the required traits. Trying to set the values of the needs in such a scenario will cause an error. To work round this you can do something like:

```lua
if somePrisoner.Needs.Alcohol then
  -- need exists so we can change it
end
```