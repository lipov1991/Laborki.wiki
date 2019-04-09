### Zadanie 1: Dodanie stylu do kontrolki EditText
Utworzyć prostokątny kształt o nazwie _bordered_edit_text_background.xml_. Promienie rogów prostokąta powinny przyjmować wartość _@dimen/bordered_edit_text_radius_. Dla parametru _stroke_ ustawić atrybuty w następujący sposób: 
* _width_ - _@dimen/bordered_edit_text_stroke_width_
* _color_ - _@color/lime_.

Następnie dodać styl o nazwie _EditText_ dziedziczący po klasie _TextAppearance.AppCompat.Small_. Atrybuty stylu powinny przyjmować następujące wartości:
* _fontFamily_ - _@font/google_sans_regular_family_ 
* _textColorHint_ - _@color/grey_
* _inputType_ - _numberDecimal_
* _background_ - _@drawable/bordered_edit_text_background_
* _paddingStart_ - _@dimen/margin_standard_
* _paddingEnd_ - _@dimen/margin_standard_
* _paddingTop_ - _@dimen/margin_small_
* _paddingBottom_ - _@dimen/margin_small_ 


### Zadanie 2: Obsługa przycisku _Dalej_
Po kliknięciu w przycisk należy wywołać metodę _shareDataListener.onEmailChanged(emailAddress)_ przekazując jej w parametrze podany przez użytkownika adres email. Klasa _MainActivity_ powinna implementować interfejs _ShareDataListener_. Po odebraniu adresu email w głównej aktywności, powinien on być zapisany w prezenterze _MainPresenter_. Zdebugować kod w celu upewnienia się, że dane są zapisywane prawidłowo.  

### Zadanie 3: Obsługa przycisku _Wstecz_
Po kliknięciu przycisku _Wstecz_ (w _actionbarze_ lub _navigationbarze_) należy wyświetlić dialog z prośbą o potwierdzenie wyjścia z aplikacji. Dialog powinien wyświetlać się tylko w przypadku, gdy liczba fragmentów na stosie jest równa 1 (tylko z poziomu głównego ekranu). Skorzystać z pomocniczej metody _showAlertDialog_ znajdującej się w pliku _AlertDialogUtils.kt_. Zmodyfikować metodę _showAlertDialog_ w taki sposób, żeby zamknięcie dialogu było możliwe tylko po kliknięciu w jeden z dwóch przycisków.
