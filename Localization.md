RMDateSelectionViewController contains three buttons whose titles can be localized. You need to assign a delegate and the delegate must implement `localizedTitleForNowButton`, `localizedTitleForCancelButton` and `localizedTitleForSelectButton`. From these methods return your localized string (for example by using `NSLocalizedString(...)`).

# Available localizations
(You are welcome to extend this list)

* English
  * Now -> Now
  * Cancel -> Cancel
  * Select -> Select
* German
  * Now -> Jetzt
  * Cancel -> Abbrechen
  * Select -> Auswählen
* Chinese (Simplified)
  * Now -> 当前时间
  * Cancel -> 取消
  * Select -> 选择
* Chinese (Traditional)
  * Now -> 當前時間
  * Cancel -> 取消
  * Select -> 選擇
* Spanish
  * Now -> Ahora
  * Cancel -> Cancelar
  * Select -> Seleccionar
* Dutch
  * Now -> Nu
  * Cancel -> Annuleer
  * Select -> Selecteer
* Russian
  * Now -> Сейчас
  * Cancel -> Отменить
  * Select -> Выбрать
* Vietnamese
  * Now -> Bây Giờ
  * Cancel -> Thoát
  * Select -> Chọn