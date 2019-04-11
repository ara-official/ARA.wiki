### `import { Redirect } from 'react-router-dom';` 사용하여, `Enter` 키 눌렀을 때 `page 이동`하는 것 구현
* 검색 화면 (iPhone XS)

|PAGE A|PAGE B|PAGE B|PAGE B|
|:-|:-|:-|:-|
|<img src="https://github.com/ara-official/ARA/blob/master/front-end/img/run_on__iphone_xs/KakaoTalk_Photo_2019-04-12-02-16-26.jpeg?raw=true"/>|<img src="https://github.com/ara-official/ARA/blob/master/front-end/img/run_on__iphone_xs/KakaoTalk_Photo_2019-04-12-02-16-36.jpeg?raw=true"/> |<img src="https://github.com/ara-official/ARA/blob/master/front-end/img/run_on__iphone_xs/KakaoTalk_Photo_2019-04-12-02-16-42.jpeg?raw=true"/> |<img src="https://github.com/ara-official/ARA/blob/master/front-end/img/run_on__iphone_xs/KakaoTalk_Photo_2019-04-12-02-16-47.jpeg?raw=true"/> |

* 그냥 code 붙여 놓았다. 설명 생략

<pre><code>
import React from 'react'
import { connect } from 'react-redux';
import Start from '../components/Start';

// import * as counterActions from '../store/modules/counter';
import * as searchActions from '../store/modules/search';

import { Redirect } from 'react-router-dom';


class StartContainer extends React.Component{
    state = {
        redirect: false
    }
    
    handleChange = (e) => {
        const { changeInput } = this.props;
        changeInput(e.target.value);
    }

    handleInsert = (e) => {
        this.props.insert(this.props.input)
    }
    
    handleKeyPress = (e) => {
        if(e.key === 'Enter')
        {
            this.setState({
                redirect: true
            })
        }
    }
    handleRedirect = () => {
        if(this.state.redirect === true)
        {
            console.log('Enter !' + this.props.input);
            
            return <Redirect to='/MapAndList' />;
        }
    }
    

    render(){
        const {input, destination} = this.props;
        const {handleChange, handleInsert, handleKeyPress} = this;
        return(
            &lt;div/&gt;
                {this.handleRedirect()}
                &lt;Start 
                    input={input} handleChange={handleChange} 
                    destination={destination} handleInsert={handleInsert}
                    handleKeyPress={handleKeyPress}
                /&gt;
            &lt;/div&gt;
       );
    }
}

// [1] props 값으로 넣어 줄 state를 정의
const mapStateToProps = ({search}) =&gt; ({
    input: search.get('input'),
    destination: search.get('destination')
});

// [2] props 값으로 넣어 줄 action을 정의
const mapDispatchToProps = (dispatch) =&gt; ({
    changeInput: (value) => dispatch(searchActions.changeInput(value)),
    insert: (text) => dispatch(searchActions.insert(text))
});

export default connect(mapStateToProps, mapDispatchToProps)(StartContainer);
</code></pre>