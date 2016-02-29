Tampermonkey script:



    // ==UserScript==
    // @name         VersionOne Swimlane collapse
    // @version      1.0
    // @description  Collapse swimlanes when clickin on the headers
    // @author       Justin Reid
    // @include        https://www13.v1host.com/GettyImagesEnterprise/Default.aspx?menu=StoryBoardPage*
    // @grant        none
    // ==/UserScript==
    
    var index, len;
    var elems=document.getElementsByClassName('group-by-header');
    
    for (index=0, len = document.getElementsByClassName('group-by-header').length; index<len; index++) {
    
        // by default, collapse all the swimlanes
        if (elems[index].nextSibling) {
            elems[index].nextSibling.style.display='none';
        }
        elems[index].onclick=function(){
            var content = this.nextSibling; 
            console.log("here2", this);
            content.style.display = (content.style.display=='none'? '' : 'none');
        }
    }
    
    jQuery('.story-card').each(function(index, value) {
        if (value.textContent.toLowerCase().indexOf('ps') >= 0) jQuery(value).css('background', 'orange');
    });