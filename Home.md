Welcome to the scroll-component wiki!

It will helpful for react-users

It supports only for who needs to handle div scrolling

It supports both Vertical and Horizontal then Forward and Backward options.


It has viewPort support -- helps find the tags in viewport when scrolling the box. If it in viewport the the callback will be fired. 
viewPort = { selectors : [".video_box"],  callback : ()=>{}  }

Selectors property matched events the callback will be fired when scrolling the box.
reaches={ selectors : ["#id",".box-view"], callback : ()=>{}  }
 
Distances property matched events the callback will be fired when scrolling the box.
reaches={ distances : ["300" , "800" ], callback : ()=>{}  }

Scroll Events 
 * onScrollStart
 * onScrollEnd
 * onScrollForward
 * onScrollBackward
 * onScrollProcess


``` 
import React from 'react';
import ScrollComponent from '../ScrollComponent';

export default class ContentViewLayout extends React.Component {

	constructor(props)
	{
		super(props);
		this.state={};
		this.onscrollHeaderSticky = this.onscrollHeaderSticky.bind(this);
	}
	
	onviewPort(videoTag, inViewPortObj , towards , scrollTag ){
             //inViewPortObj { isTotal , isPart }
            if( inViewPortObj.isTotal ){
                  VideoPlayer(videoTag).Play();
            }         
	}
	
        onscrollEnd(tag){
		console.log(tag, "onscrollEnd");
	}
	
	onscrollHeaderSticky(distance, towards, scrollTag){
		
		if( towards == "Forward"){
			
			this.setState( { stickyClass : 'stickyTop' } )
		}
		else{
			
			this.setState( { stickyClass : null } )
		}
	}
	
	render() {

		 let contentViewClassNames =  "helpercontainer "+(this.props.contentViewClass || '');

		 contentViewClassNames += " "+(this.state.stickyClass || '');

		 return (<ScrollComponent classNames={contentViewClassNames}
		 
		 reaches={ {
			 	distances : ["100"],
			 	callback : this.onscrollHeaderSticky
		 }}
		 
		 viewPort = {{
			 selectors : [".video_box"],
			 callback : this.onviewPort
		 }}
		 
		
		 onScrollEnd={this.onscrollEnd}  > {this.props.children}  </ScrollComponent>)
	}
}


```

