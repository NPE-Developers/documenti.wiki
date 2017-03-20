# SDK
```
SDK (Non è da considerarsi un pacchetto)
|- client (non penso che serva essendo un SDK e quindi non parte diretta dell'applicazione)
    |- component *1
        |- BaseComponent
        |- layout
            |- BaseLayout
            |- HorizontalLayout
            |- VerticalLayout
        |- widget
            |- BaseWidget
            |- text *2
                |- view
                    |- TextWidget
                    |- TextWidgetView
                |- presenter
                    |- TextWidgetPresenter
                |- style
                    |- TextStyle
                    |- UrlsStyle
            |- button
                |- ...
            |- checklist
                |- ...
            |- ...
    |- bubble
        |- BaseBubble
        |- MarkdownBubble
        |- AlertBubble
```

# Applicazione
```
Applicazione (Non è da considerarsi un pacchetto)
|- client
    |- item
        |- add
            |- view
                |- AddItemView
                |- AddItemViewImpl
            |- presenter
                |- AddItemViewPresenter
        |- remove
            |- view
                |- RemoveItemView
                |- RemoveItemViewImpl
            |- presenter
                |- RemoveItemViewPresenter
        |- input
            |- view
                |- InputItemInfoView
                |- InputItemInfoViewImpl
            |- presenter
                |- InputIntemInfoViewPresenter
        |- modify
            |- view
                |- ModifyItemView
                |- ModifyItemViewImpl
            |- presenter
                |- ModifyItemPresenter
    |- list
        |- create
            |- view
                |- CreateListView
                |- CreateListViewImpl
            |- presenter
                |- CreateListViewPresenter
        |- delete
            |- view
                |- DeleteListView
                |- DeleteListViewImpl
            |- presenter
                |- DeleteListViewPresenter
    |- chat
        |- ChatSource

|- server
    |- database
        |- DatabaseSource

|- usecase (questi eseguono metà sul client e metà sul server quindi non possono andare in nessuna delle due cartelle)
    |- list
        |- ModifyListUseCase
        |- ManageListsUseCase
        |- ShareListUseCase
        |- ForwardListUseCase
        |- GetListInfoUseCase
    |- item
        |- GetItemInfoUseCase
    |- popup
        |- ShowPopupUseCase

|- exception (ciò che è contenuto qua viene usato un po' dappertutto)
    |- Exception
    |- BadParameterException

|- data (ciò che è contenuto qua viene usato un po' dappertutto)
    |- ListData
    |- ListItem

```



#Note generali
*1 I nome dei packages vanno **sempre** al singolare, tutti in minuscolo e devono essere più corti possibili ma allo stesso tempo identificativi del loro contenuto guardando il loro nome esteso, quindi con tutti i parenti (si può aggiungere alle norme)
*2 Tenere solo la parte del nome del widget che identifica cosa fa, essendo che il pacchetto sarà components.widget.text si capisce di che widget si sta parlando

