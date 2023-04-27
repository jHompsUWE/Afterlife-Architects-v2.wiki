# UI purchase windows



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

the Karma user interface (UI) window is used to access the building system so karma stations can be built in the game world.  

![Karma](https://user-images.githubusercontent.com/92106750/234939780-66816aa9-831d-4483-a27b-36d5c7816c2d.png)

the Topias user interface (UI) window is used to access the building system so Topias can be built in the game world.  

![Topias](https://user-images.githubusercontent.com/92106750/234940149-2052a6fa-02f2-41e4-be6f-e01bac9b119b.png)

the Training Centre user interface (UI) window is used to access the building system so Training Centres can be built in the game world. 

![TrainingCenters](https://user-images.githubusercontent.com/92106750/234940618-66637cd5-8354-4e23-bb93-61c1d08a8385.png)

The code for making a UI window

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

when a UI window is made it requires parameters to be set the first is the _windowPosition, a vector of an X and Y position, which allows the window to be placed in the game world at a certain location. the next is the _d3dDevice so the window knows the device it belongs to, then a std::string _filepath, this is the background image location in the project. lastly, _setScale a vector of an X and Y to set the scale of the window based on the background. image              

code for setting the position of the UI window.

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

this function receives a Vector2 _panelPosition from the constructor and sets the position of the UI window.  

The code for updating the size of the UI Window is as follows.
 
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

this function updates a Vector2 game_res from the constructor and updates the position and the scale of the UI window.  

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