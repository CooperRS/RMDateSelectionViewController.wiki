**Warning: The information on this page is deprecated as of version 1.5.0.**

RMDateSelectionViewController contains three buttons whose titles can be localized. You can assign a localized title for every one of the three buttons in the following way:
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [RMDateSelectionViewController setLocalizedTitleForNowButton:@"Jetzt"];
    [RMDateSelectionViewController setLocalizedTitleForCancelButton:@"Abbrechen"];
    [RMDateSelectionViewController setLocalizedTitleForSelectButton:@"Auswählen"];
    
    //...
    
    return YES;
}
```

If you want to support multiple localizations you can make use of `NSLocalizedString(...)`.

# Available localizations
(You are welcome to extend this list. If you do please consider to also extend the list of [RMPickerViewController](https://github.com/CooperRS/RMPickerViewController/wiki/Localization))

* Chinese (Simplified)
  * Now -> 当前时间
  * Cancel -> 取消
  * Select -> 选择
* Chinese (Traditional)
  * Now -> 當前時間
  * Cancel -> 取消
  * Select -> 選擇
* Czech
  * Now -> Nyní
  * Cancel -> Zrušit
  * Select -> Vybrat
* Danish
  * Now -> Nu
  * Cancel -> Annuller
  * Select -> Vælg
* Dutch
  * Now -> Nu
  * Cancel -> Annuleer
  * Select -> Selecteer
* English
  * Now -> Now
  * Cancel -> Cancel
  * Select -> Select
* French
  * Now -> Maintenant
  * Cancel -> Annuler
  * Select -> Sélectionner
* German
  * Now -> Jetzt
  * Cancel -> Abbrechen
  * Select -> Auswählen
* Greek
  * Now -> Τώρα
  * Cancel -> Άκυρο
  * Select -> Επιλογή
* Polish
  * Now -> ?? :/
  * Cancel -> Anuluj
  * Select -> Wybierz
* Portuguese
  * Now -> Agora
  * Cancel -> Cancelar
  * Select -> Selecionar
* Russian
  * Now -> Сейчас
  * Cancel -> Отменить or Отмена
  * Select -> Выбрать
* Spanish
  * Now -> Ahora
  * Cancel -> Cancelar
  * Select -> Seleccionar
* Swedish
  * Now -> Nu
  * Cancel -> Avbryt
  * Select -> Välj
* Vietnamese
  * Now -> Bây Giờ
  * Cancel -> Thoát
  * Select -> Chọn