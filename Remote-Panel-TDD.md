# Remote Panel interface (UI)

The Remote Panel is the main panel the user uses to interact with all other systems of Afterlife. 

Attributes:

- **panel_back_ground:** vector of pointers to ImageGO2D objects that point to the panel's background image.
- **text:** vector of pointers to TextGO2D objects that point to the text on the button 
- **buttons:** vector of pointers to UIButtonInterFace objects that represent the buttons on the remote panel.
- **population_manager:** pointer to a PopulationManager object.
- **economy_manager:** pointer to the EcononmanyManager object.

Functions:
- **reSize:** updates the scale and position of the UI based on the screen resolution.
- **setPostion:** sets the position of the Remote panel.
- **setScale:** sets the scale of the Remote panel.

the UI Remote panel interacts with all in-game systems including the build system, and the camera system and accesses all the macro and micro game management systems.        

![UIPanel](https://user-images.githubusercontent.com/92106750/234882459-ec700724-90e4-42fb-abc7-2c9f31a07a4d.png)

The code for making the UI remote panel.

        UIPanel::UIPanel(Vector2 _panelPosition, ID3D11Device*_d3dDevice, std::string _filepath,Vector2 _newScale)
        {
            //setup for button background
            panel_back_ground = new ImageGO2D(_filepath, _d3dDevice);
            panel_back_ground->SetOrigin(Vector2(0, 0));
            panel_back_ground->SetScale(Vector2(0.8,0.7));
            
            //sets res
            panel_res = Vector2(panel_back_ground->GetRes().x
                * panel_back_ground->GetScale().x, panel_back_ground->GetRes().y
                * panel_back_ground->GetScale().y);
	        
            panel_pos = _panelPosition;
            panel_back_ground->SetPos(panel_pos);

            population_manager = GameplaySingletons::GetPopulationManager();
            economy_manager = GameplaySingletons::GetEconomyManager();
            
            // UI game play buttons
            
            //row 1...................
            buttons.push_back(new Button<AL::BuildSys::Section, ZoneType>(Vector2(panel_pos.x + 51,panel_pos.y + 84),DataManager::GetD3DDevice()
                ,"green",AL::EventType::event_build_sys, AL::BuildSys::Section::zone, Green ,Vector2(0.8,0.7), true));
            //UI Text Vector

            text.push_back(new TextGO2D("Year: " + std::to_string(economy_manager->GetYear())));
            text[0]->SetPos(Vector2(30,35));
            text[0]->SetScale(Vector2(0.5,0.5));
            text[0]->SetColour(Color((float*)&Colors::Green));
        }


The code for updating the in-game currency is as follows:

    if (economy_manager->GetMoney() < 10000)
    {
        text[1]->ChangeString("Credit: " + std::to_string((int)economy_manager->GetMoney()));
    }
    
    else if (economy_manager->GetMoney() < 1000000)
    {
        text[1]->ChangeString("Credit: " + (std::to_string((int)economy_manager->GetMoney()/1000) + " K"));
    }

    else if (economy_manager->GetMoney() > 1000000)
    {
        text[1]->ChangeString("Credit: " + (std::to_string((int)economy_manager->GetMoney()/1000000) + " M"));
    }

    //converts float to string to int
    text[0]->ChangeString("Year: " +std::to_string((int)economy_manager->GetYear()));
    text[2]->ChangeString(std::to_string((int)population_manager->GetTotalSouls()));

code for setting the position of the UI remote window.

    void UIPanel::setPostion(Vector2 _panelPosition)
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

The code for updating the size of the remote UI panel is as follows.
 
    void UIPanel::reSize(Vector2 game_res)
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

    bool UIPanel::isInsidePanel(Vector2& point) const
    {
        if(point.x >= panel_pos.x && point.x <= (panel_pos.x + panel_res.x) &&
           point.y >= panel_pos.y && point.y <= (panel_pos.y + panel_res.y))
               return true;
        
        return false;
    }


[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Scott Knapp