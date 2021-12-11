## GUI Data Binding for Haskell

Bind [mutable data](http://hackage.haskell.org/packages/archive/binding-core/0.2.1/doc/html/Data-Variable.html) and [lists](http://hackage.haskell.org/packages/archive/binding-core/0.2.1/doc/html/Data-Binding-List.html) to `IO` objects, such as [Gtk2Hs](http://hackage.haskell.org/packages/archive/binding-gtk/0.2.1/doc/html/Graphics-UI-Gtk-Binding.html) or [WxHaskell](http://hackage.haskell.org/packages/archive/binding-wx/0.2/doc/html/Graphics-UI-WX-Binding.html) widgets.

Demo programs, [HUnit](http://hunit.sourceforge.net), and [QuickCheck](http://www.haskell.org/haskellwiki/Introduction_to_QuickCheck2) tests (via [HTF](http://hackage.haskell.org/package/HTF)) are included.

```haskell
data Person = Person {name::String, age::Int, active::Bool} deriving (Read, Show)
main = do --load data into a binding list
          bl <- toBindingList $ read f :: IO (BindingList IORef Person)
          --create widgits
          name' <- entryNew
          age' <- spinButtonNewWithRange 0 120 1
          active' <- checkButtonNew
          --bind them
          nav <- navigation bl $ Person "" 0 False
          bindControl bl name name' entryText (\p n -> p {name = n})
          bindControl bl (fromIntegral . age) age' spinButtonValue (\p a -> p {age = round a})
          bindControl bl active active' toggleButtonActive (\p a -> p {active = a})
```
(from [binding-gtk/demo/lists.hs](../blob/master/binding-gtk/demo/lists.hs))
![binding a list](Binding.png)