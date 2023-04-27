# Gates



Attributes:

- **windowBackGround:** vector of pointers to ImageGO2D objects that point to the gates background image.
- **text_vec:** vector of pointers to TextGO2D objects that point to the text on the button 
- **buttons:** vector of pointers to UIButtonInterFace objects that represent the buttons on the remote panel.

Functions:
- **reSize:** updates the scale and position of the UI window based on the screen resolution.
- **setPostion:** sets the position of the UI window.
- **setScale:** sets the scale of the UI window.

the Gate user interface (UI) window is used to access the building system so gates can be built in the game world.       

![Gates](https://user-images.githubusercontent.com/92106750/234934770-64a18fea-6d4d-4568-8afe-1bfe14efdd9f.png)



The code for making the Gate UI window

    UIWindow::UIWindow(Vector2 _windowPosition, ID3D11Device* _d3dDevice,
        std::string _filepath, Vector2 _setScale)
    {
        //setup for window background
        windowBackGround = new ImageGO2D(_filepath, _d3dDevice);
        windowBackGround->SetOrigin(Vector2(0, 0));
        windowBackGround->SetScale(Vector2(_setScale));
        
        //sets window res
        window_res = Vector2(windowBackGround->GetRes().x
            * windowBackGround->GetScale().x, windowBackGround->GetRes().y
            * windowBackGround->GetScale().y);

        // sets window pos
        window_pos = _windowPosition - window_res/2;
        windowBackGround->SetPos(window_pos);
        
        AL::NewEventManager::AddEventReceiver(false, this, AL::EventType::event_cursor_interact);
    } 


code for setting the position of the UI Gate window.

    void UIWindow::setPostion(Vector2 _panelPosition)
    {
        if(_panelPosition == panel_pos) return;
        
        //Updates the position of the panel with a 
        const Vector2 offset = _panelPosition - panel_pos;
        panel_back_ground->SetPos(_panelPosition);

        for (auto& button : buttons)
        {
            button->setPostion(button->getPosition() + offset);
        }

        for(auto& t : text)
        {
            t->SetPos(t->GetPos() + offset);
        }
        
        panel_pos = _panelPosition;
    }

The code for updating the size of the Gate UI panel is as follows.
 
    void UIWindow::reSize(Vector2 game_res)
    {
        auto& scale = panel_back_ground->ReSize
        (game_res.x, game_res.y);
        panel_pos = panel_pos * scale;
        panel_res = panel_res * scale;
        
        for (auto& button : buttons)
        {
            button->reSize(game_res);
        }

        // updates texts
        for (auto& text : text)
        {
            text->ReSize(game_res.x,game_res.y);
        }
    }



code for checking if the mouse cursor is over the window.

    bool UIWindow::isInsidePanel(Vector2& point) const
    {
        if(point.x >= panel_pos.x && point.x <= (panel_pos.x + panel_res.x) &&
           point.y >= panel_pos.y && point.y <= (panel_pos.y + panel_res.y))
               return true;
        
        return false;
    }
code showing the update for when a window is resized 

        //updates buttons
        for (const auto& button : buttons)
        {
            button->update(_gameData);
            if(button->close_window)
            {
                setVisibility(false);
                button->close_window = false;
            }
        }
     
        //window background
        windowBackGround->Tick(_gameData);

        //updates texts
        for (const auto& text : text_vec)
        {
            if(text != nullptr)
            {
                text->Tick(_gameData);
            }
        }

this allows the each button and texts inside the window to update with the window itself 

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Scott Knapp